# crm-demo
import React, { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter as Router, Routes, Route, Link, Navigate, useNavigate, useParams } from "react-router-dom";
import { configureStore, createSlice, createAsyncThunk } from "@reduxjs/toolkit";
import { Provider, useSelector, useDispatch } from "react-redux";
import axios from "axios";
import { LineChart, Line, XAxis, YAxis, Tooltip, ResponsiveContainer, CartesianGrid } from "recharts";

/*
  Cleaned and fixed React + Redux demo front-end for the CRM assessment.

  Fix performed: removed an extra/stray closing brace that caused a syntax error
  (Unexpected token) and ensured all slices, reducers, and exports are well-formed.

  Also retains earlier runtime-safe changes to avoid `process is not defined` by
  guarding access to process.env and dynamically importing socket.io-client.
*/

const API_BASE = (typeof process !== 'undefined' && process.env && process.env.REACT_APP_API_BASE)
  ? process.env.REACT_APP_API_BASE
  : (typeof window !== 'undefined' && window.__ENV && window.__ENV.API_BASE) || "http://localhost:4000/api/v1";

const SOCKET_URL = (typeof process !== 'undefined' && process.env && process.env.REACT_APP_SOCKET_URL)
  ? process.env.REACT_APP_SOCKET_URL
  : (typeof window !== 'undefined' && window.__ENV && window.__ENV.SOCKET_URL) || "http://localhost:4000";

/** --------------------
 *  Axios instance
 * -------------------- */
const api = axios.create({ baseURL: API_BASE });

// Attach token if exists
api.interceptors.request.use((cfg) => {
  const token = localStorage.getItem("crm_token");
  if (token) cfg.headers.Authorization = `Bearer ${token}`;
  return cfg;
});

/** --------------------
 *  Redux slices & store
 * -------------------- */

const loginThunk = createAsyncThunk("auth/login", async ({ email, password }, { rejectWithValue }) => {
  try {
    const res = await api.post("/auth/login", { email, password });
    return res.data; // { token, user }
  } catch (err) {
    return rejectWithValue(err.response?.data || { message: err.message });
  }
});

const authSlice = createSlice({
  name: "auth",
  initialState: { user: null, token: localStorage.getItem("crm_token") || null, loading: false, error: null },
  reducers: {
    logout(state) {
      state.user = null;
      state.token = null;
      localStorage.removeItem("crm_token");
    },
    setUser(state, action) {
      state.user = action.payload;
    },
    // Allows setting token+user locally (used by demo login in preview)
    loginSuccess(state, action) {
      state.loading = false;
      state.error = null;
      state.token = action.payload.token;
      state.user = action.payload.user;
      try { localStorage.setItem("crm_token", action.payload.token); } catch (e) { /* ignore */ }
    }
  },
  extraReducers: (builder) => {
    builder
      .addCase(loginThunk.pending, (state) => { state.loading = true; state.error = null; })
      .addCase(loginThunk.fulfilled, (state, action) => {
        state.loading = false;
        state.error = null;
        state.token = action.payload.token;
        state.user = action.payload.user;
        localStorage.setItem("crm_token", action.payload.token);
      })
      .addCase(loginThunk.rejected, (state, action) => { state.loading = false; state.error = action.payload?.message || "Login failed"; });
  }
});

const leadsThunk = createAsyncThunk("leads/fetch", async (_, { rejectWithValue }) => {
  try { const res = await api.get("/leads"); return res.data; } catch (err) { return rejectWithValue(err.response?.data || { message: err.message }); }
});

const leadsSlice = createSlice({
  name: "leads",
  initialState: { items: [], loading: false, error: null },
  reducers: {},
  extraReducers: (b) => {
    b.addCase(leadsThunk.pending, (s) => { s.loading = true; s.error = null; })
     .addCase(leadsThunk.fulfilled, (s, a) => { s.loading = false; s.items = a.payload; })
     .addCase(leadsThunk.rejected, (s, a) => { s.loading = false; s.error = a.payload?.message || 'Failed to load leads'; });
  }
});

const notificationsSlice = createSlice({
  name: "notifications",
  initialState: { items: [] },
  reducers: {
    pushNotification(state, action) { state.items.unshift(action.payload); if (state.items.length > 50) state.items.pop(); },
    clearNotifications(state) { state.items = []; }
  }
});

const store = configureStore({
  reducer: { auth: authSlice.reducer, leads: leadsSlice.reducer, notifications: notificationsSlice.reducer }
});

/** --------------------
 *  Socket provider hook (dynamic import to avoid `process` issues at module-eval time)
 * -------------------- */
function useSocket() {
  const dispatch = useDispatch();

  useEffect(() => {
    // Only run in browser
    if (typeof window === 'undefined') return;

    let socket = null;
    let cancelled = false;

    (async () => {
      try {
        // Dynamically import socket.io-client at runtime
        const ioModule = await import('socket.io-client');
        // The library might export as default or named; handle both
        const io = ioModule.default || ioModule;

        const token = localStorage.getItem("crm_token");
        socket = io(SOCKET_URL, { auth: { token } });

        socket.on("connect", () => {
          if (cancelled) return;
          console.log("socket connected", socket.id);
        });

        socket.on("notification", (payload) => {
          if (cancelled) return;
          dispatch(notificationsSlice.actions.pushNotification(payload));
        });

        socket.on("disconnect", () => console.log("socket disconnected"));
      } catch (err) {
        // If dynamic import fails, log a helpful message (this can happen if the bundler blocks dynamic imports)
        console.error('Failed to load socket.io-client dynamically:', err);
      }
    })();

    return () => {
      cancelled = true;
      try { if (socket) socket.disconnect(); } catch (e) { /* ignore */ }
    };
  }, [dispatch]);
}

/** --------------------
 *  Small UI building blocks
 * -------------------- */
const Navbar = () => {
  const auth = useSelector((s) => s.auth);
  const dispatch = useDispatch();
  const navigate = useNavigate();
  return (
    <nav className="bg-white border-b shadow-sm px-4 py-3 flex items-center justify-between">
      <div className="flex items-center gap-4">
        <Link to="/" className="font-bold text-lg">Acme CRM</Link>
        <Link to="/leads" className="text-sm text-gray-600">Leads</Link>
        <Link to="/dashboard" className="text-sm text-gray-600">Dashboard</Link>
      </div>
      <div className="flex items-center gap-4">
        {auth.user ? (
          <>
            <span className="text-sm text-gray-700">{auth.user.name} ({auth.user.role})</span>
            <button className="text-sm bg-red-500 text-white px-3 py-1 rounded" onClick={() => { dispatch(authSlice.actions.logout()); navigate('/login'); }}>Logout</button>
          </>
        ) : (
          <Link to="/login" className="text-sm text-gray-700">Login</Link>
        )}
      </div>
    </nav>
  );
};

/** --------------------
 *  Pages
 * -------------------- */

function Protected({ children, roles = [] }) {
  const auth = useSelector((s) => s.auth);
  if (!auth.token) return <Navigate to="/login" replace />;
  if (roles.length && !roles.includes(auth.user?.role)) return <div className="p-8">Unauthorized</div>;
  return <>{children}</>;
}

function Login() {
  const dispatch = useDispatch();
  const auth = useSelector((s) => s.auth);
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const navigate = useNavigate();

  useEffect(() => { if (auth.token) navigate('/'); }, [auth.token, navigate]);

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await dispatch(loginThunk({ email, password })).unwrap();
      navigate('/dashboard');
    } catch (err) {
      // error is handled in slice; you can show toast
    }
  };

  const handleDemoLogin = () => {
    // Demo login for front-end preview (no backend required)
    const demoUser = { id: 999, name: 'Demo User', role: 'Admin', email: 'demo@preview' };
    const demoToken = 'demo-token-preview';
    dispatch(authSlice.actions.loginSuccess({ token: demoToken, user: demoUser }));
    // Navigate after a small delay to simulate network
    setTimeout(() => navigate('/dashboard'), 150);
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <form onSubmit={handleSubmit} className="bg-white p-8 rounded shadow-md w-full max-w-md">
        <h2 className="text-2xl font-semibold mb-4">Sign in to Acme CRM</h2>
        <label className="block mb-2 text-sm">Email</label>
        <input className="w-full border p-2 mb-3 rounded" value={email} onChange={(e) => setEmail(e.target.value)} />
        <label className="block mb-2 text-sm">Password</label>
        <input type="password" className="w-full border p-2 mb-4 rounded" value={password} onChange={(e) => setPassword(e.target.value)} />
        <button type="submit" className="w-full bg-blue-600 text-white py-2 rounded">{auth.loading ? 'Signing...' : 'Sign In'}</button>

        <div className="mt-3 text-center">
          <button type="button" onClick={handleDemoLogin} className="w-full bg-gray-800 text-white py-2 rounded">Demo login (preview)</button>
        </div>

        <div className="mt-3 text-xs text-gray-500">Use the Demo login when running the front-end preview without a backend. It creates a temporary token and user locally.</div>

        {auth.error && <div className="mt-3 text-sm text-red-600">{auth.error}</div>}
      </form>
    </div>
  );
}

function Dashboard() {
  const [metrics, setMetrics] = useState({});
  const [chartData, setChartData] = useState([]);

  useEffect(() => {
    let mounted = true;
    const fetch = async () => {
      try {
        const res = await api.get('/analytics/overview');
        if (!mounted) return;
        setMetrics(res.data.metrics || {});
        setChartData(res.data.chart || []);
      } catch (err) {
        console.error('dashboard load err', err);
      }
    };
    fetch();
    return () => { mounted = false; };
  }, []);

  return (
    <div className="p-6">
      <h1 className="text-2xl font-semibold mb-4">Dashboard</h1>
      <div className="grid grid-cols-3 gap-4 mb-6">
        <div className="p-4 bg-white rounded shadow"> <div className="text-sm text-gray-500">Total Leads</div> <div className="text-2xl font-bold">{metrics.totalLeads ?? '—'}</div> </div>
        <div className="p-4 bg-white rounded shadow"> <div className="text-sm text-gray-500">Open Opportunities</div> <div className="text-2xl font-bold">{metrics.openOpp ?? '—'}</div> </div>
        <div className="p-4 bg-white rounded shadow"> <div className="text-sm text-gray-500">My Activities</div> <div className="text-2xl font-bold">{metrics.myActivities ?? '—'}</div> </div>
      </div>

      <div className="bg-white p-4 rounded shadow h-72">
        <h3 className="mb-2 font-medium">Leads / Month</h3>
        <ResponsiveContainer width="100%" height={220}>
          <LineChart data={chartData}>
            <CartesianGrid strokeDasharray="3 3" />
            <XAxis dataKey="month" />
            <YAxis />
            <Tooltip />
            <Line type="monotone" dataKey="value" strokeWidth={2} />
          </LineChart>
        </ResponsiveContainer>
      </div>
    </div>
  );
}

function Leads() {
  const dispatch = useDispatch();
  const leads = useSelector((s) => s.leads.items);
  const loading = useSelector((s) => s.leads.loading);

  useEffect(() => { dispatch(leadsThunk()); }, [dispatch]);

  return (
    <div className="p-6">
      <div className="flex items-center justify-between mb-4">
        <h1 className="text-xl font-semibold">Leads</h1>
        <Link to="/leads/new" className="inline-block bg-green-600 text-white px-3 py-1 rounded">New Lead</Link>
      </div>
      <div className="bg-white rounded shadow">
        {loading ? (
          <div className="p-6">Loading...</div>
        ) : (
          <table className="w-full table-auto">
            <thead className="text-left bg-gray-50">
              <tr>
                <th className="p-3">Name</th>
                <th className="p-3">Company</th>
                <th className="p-3">Owner</th>
                <th className="p-3">Status</th>
                <th className="p-3">Actions</th>
              </tr>
            </thead>
            <tbody>
              {leads.map((l) => (
                <tr key={l.id} className="border-t">
                  <td className="p-3">{l.name}</td>
                  <td className="p-3">{l.company}</td>
                  <td className="p-3">{l.owner?.name}</td>
                  <td className="p-3">{l.status}</td>
                  <td className="p-3"><Link to={`/leads/${l.id}`} className="text-blue-600">Open</Link></td>
                </tr>
              ))}
            </tbody>
          </table>
        )}
      </div>
    </div>
  );
}

function LeadDetail() {
  const { id } = useParams();
  const [lead, setLead] = useState(null);
  const [activities, setActivities] = useState([]);
  const [note, setNote] = useState("");

  useEffect(() => {
    let mounted = true;
    const load = async () => {
      try {
        const res = await api.get(`/leads/${id}`);
        if (!mounted) return;
        setLead(res.data.lead);
        setActivities(res.data.activities || []);
      } catch (err) { console.error(err); }
    };
    load();
    return () => { mounted = false; };
  }, [id]);

  const addNote = async () => {
    if (!note.trim()) return;
    try {
      const res = await api.post(`/leads/${id}/activities`, { type: 'note', text: note });
      setActivities((p) => [res.data, ...p]);
      setNote('');
    } catch (err) {
      console.error('add note err', err);
    }
  };

  if (!lead) return <div className="p-6">Loading lead...</div>;

  return (
    <div className="p-6">
      <div className="bg-white p-4 rounded shadow mb-4">
        <div className="flex justify-between items-start">
          <div>
            <h2 className="text-xl font-semibold">{lead.name}</h2>
            <div className="text-sm text-gray-600">{lead.company} • {lead.email}</div>
            <div className="mt-2 text-sm">Owner: {lead.owner?.name}</div>
          </div>
          <div className="text-right">
            <div className="text-sm text-gray-500">Status</div>
            <div className="font-medium">{lead.status}</div>
          </div>
        </div>
      </div>

      <div className="grid grid-cols-3 gap-4">
        <div className="col-span-2 bg-white p-4 rounded shadow">
          <h3 className="font-semibold mb-3">Activity Timeline</h3>
          <div className="mb-4">
            <textarea value={note} onChange={(e) => setNote(e.target.value)} className="w-full border p-2 rounded mb-2" rows={3} />
            <div className="flex gap-2">
              <button className="bg-blue-600 text-white px-3 py-1 rounded" onClick={addNote}>Add Note</button>
            </div>
          </div>

          <div>
            {activities.map((a) => (
              <div key={a.id} className="border-t py-3">
                <div className="text-sm text-gray-600">{new Date(a.createdAt).toLocaleString()}</div>
                <div className="mt-1">{a.type === 'note' ? a.text : `${a.type} — ${a.summary ?? ''}`}</div>
              </div>
            ))}
          </div>
        </div>

        <div className="bg-white p-4 rounded shadow">
          <h3 className="font-semibold mb-3">Lead Details</h3>
          <div className="text-sm text-gray-700"><strong>Assigned:</strong> {lead.owner?.name}</div>
          <div className="text-sm text-gray-700"><strong>Phone:</strong> {lead.phone}</div>
          <div className="text-sm text-gray-700"><strong>Source:</strong> {lead.source}</div>
        </div>
      </div>
    </div>
  );
}

function NotificationsPanel() {
  const items = useSelector((s) => s.notifications.items);
  const dispatch = useDispatch();
  return (
    <div className="fixed right-4 bottom-4 w-96 max-w-full">
      <div className="bg-white rounded shadow overflow-hidden">
        <div className="p-3 border-b flex justify-between items-center">
          <strong>Notifications</strong>
          <button className="text-sm text-gray-500" onClick={() => dispatch(notificationsSlice.actions.clearNotifications())}>Clear</button>
        </div>
        <div className="max-h-80 overflow-auto">
          {items.length === 0 ? <div className="p-3 text-sm text-gray-500">No notifications</div> : items.map((n, i) => (
            <div key={i} className="p-3 border-b">
              <div className="text-sm text-gray-600">{new Date(n.ts || Date.now()).toLocaleString()}</div>
              <div className="mt-1">{n.message}</div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

/** --------------------
 *  App component + router
 * -------------------- */

function App() {
  useSocket();
  return (
    <Router>
      <div className="min-h-screen bg-gray-100">
        <Navbar />
        <Routes>
          <Route path="/login" element={<Login />} />
          <Route path="/" element={<Protected><div className="p-6">Welcome to Acme CRM. Go to <Link to="/dashboard" className="text-blue-600">Dashboard</Link></div></Protected>} />
          <Route path="/dashboard" element={<Protected><Dashboard /></Protected>} />
          <Route path="/leads" element={<Protected><Leads /></Protected>} />
          <Route path="/leads/new" element={<Protected roles={["Admin","Manager"]}><div className="p-6">New lead form (implement)</div></Protected>} />
          <Route path="/leads/:id" element={<Protected><LeadDetail /></Protected>} />
        </Routes>
        <NotificationsPanel />
      </div>
    </Router>
  );
}

// Root render - default export is used for preview environments
export default function RootApp() {
  return (
    <Provider store={store}>
      <App />
    </Provider>
  );
}

// For local preview during development (optional)
if (document.getElementById('root')) {
  const root = createRoot(document.getElementById('root'));
  root.render(<RootApp />);
}

/*
  Quick notes:
  - Run: npm install react-router-dom @reduxjs/toolkit react-redux axios socket.io-client recharts
  - If you still see `process is not defined`, ensure your bundler provides `process.env` or use the guarded API_BASE/SOCKET_URL variables above.
  - Tailwind: configure in project or remove classes and use plain CSS/Bootstrap.
  - API endpoints used (placeholders):
      POST /auth/login -> { token, user }
      GET /leads -> [lead]
      GET /leads/:id -> { lead, activities }
      POST /leads/:id/activities -> activity
      GET /analytics/overview -> { metrics, chart }
  - Socket: emits "notification" events with payload { ts, message }
*/
