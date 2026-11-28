# NEXUS Control – Frontend Only

This folder contains the React + Vite dashboard. The separate Node/Express backend has been removed.

## Run the dashboard

```bash
npm install
npm run dev
```

## Connect to the ESP32 directly

Create a `.env` file in this folder (next to `package.json`) and set:

```env
VITE_ESP32_URL=http://YOUR_ESP32_IP
VITE_CAM_URL=http://YOUR_CAMERA_STREAM_URL
```

The dashboard reads robot status from `GET /api/status` on the ESP32. The ESP32 must allow browser requests from the Vite development origin (CORS). Without a reachable ESP32, the UI uses its local/demo behavior where supported.

There is no Node/Express server or MariaDB service in this frontend-only project. Features that require server-side authentication, persistent database storage, or backend APIs need to be implemented on the ESP32 or via an external service.
