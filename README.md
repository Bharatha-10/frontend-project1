# Plate Scanner — Food Image Classifier

A full-stack app that classifies a photo of food into one of five classes —
**Pizza, Burger, Sandwich, Biryani, Dosa** — using a MobileNetV2 model. React
front end, Express API, Python/TensorFlow inference.

```
Browser (React)  →  POST /api/predict  →  Express  →  spawn predict.py  →  TensorFlow
```

Express never runs a second web server for the model — it just shells out to
`model/predict.py` for each request and reads back one line of JSON.

## Project layout

```
website/
├── frontend/   React app (Vite)
├── backend/    Express API that spawns the Python script
├── model/      train.py, predict.py, dataset/, class_labels.json
└── README.md
```

## 1. Set up the model

```bash
cd model
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Getting a dataset

`train.py` expects images sorted into folders by class:

```
model/dataset/train/<class>/*.jpg
model/dataset/validation/<class>/*.jpg
```

with `<class>` matching `pizza`, `burger`, `sandwich`, `biryani`, `dosa`. A
few Kaggle datasets that work well combined:

- "Food-101" (pizza, burger, sandwich subsets)
- "Biryani Image Dataset"
- "Indian Food Images Dataset" (for dosa)

Aim for at least 150–200 images per class in `train/` and 30–50 in
`validation/`, then run:

```bash
python train.py --epochs 10 --batch-size 32
```

This produces `food_classifier.h5` and overwrites `class_labels.json` with
the labels actually seen during training.

### Demo mode (no dataset yet)

The repo ships with a placeholder `class_labels.json` but **no** trained
`food_classifier.h5` (model weights aren't something to commit). Until you
train one, `predict.py` — and therefore the `/api/predict` route — returns a
clear error explaining that a model needs to be trained first. Everything
else (frontend, backend, health check) works without it.

## 2. Run the backend

```bash
cd backend
npm install
npm start          # http://localhost:5000
```

The server spawns `python predict.py <image>` for each request. If your
system only has a `python3` command, `routes/predict.js` automatically
retries with `python3` — no config needed either way.

## 3. Run the frontend

```bash
cd frontend
npm install
npm run dev         # http://localhost:5173
```

Vite proxies `/api/*` to `http://localhost:5000` in development (see
`vite.config.js`), so the frontend just calls `/api/predict`.

## API reference

### `POST /api/predict`

Multipart form upload, field name `image`.

```bash
curl -X POST -F "image=@test_image.jpg" http://localhost:5000/api/predict
```

Response:

```json
{ "food": "Pizza", "confidence": "98.5%" }
```

### `GET /api/health`

```json
{ "status": "ok", "model": "MobileNetV2", "timestamp": "2026-07-06T12:00:00.000Z" }
```

## Manual verification checklist

1. `curl http://localhost:5000/api/health` returns `status: ok`.
2. Home page loads with hero and upload zone.
3. Drag-and-drop and click-to-browse both preview the image.
4. "Classify food" shows the scanning animation, then a result ticket.
5. History list grows with each new scan; "Clear" empties it.
6. Toggling dark/light mode persists after a refresh.
7. About page renders the architecture and training-parameter tables.
8. Try `.jpg`, `.png`, and `.webp` inputs.
