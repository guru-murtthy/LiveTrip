# 📸 LiveTrip

### One trip. Everyone's camera. One shared memory.

**LiveTrip** is a real-time group photo synchronization platform for trips, events, and group experiences. Take a photo with the LiveTrip camera, and it automatically appears for every connected member — no manual sending, no digging through chat threads.

> **Take a photo once. Everyone in the trip sees it.**

---

## The Problem

Group trips generate hundreds of photos scattered across everyone's phones. The usual workflow:

```text
Take Photo → Open WhatsApp/Telegram → Find the group → Select photo → Send → Others save it
```

This falls apart fast at scale — photos buried in a 500-message thread, compression killing quality, someone always forgetting to share their best shots.

## The Solution

Create a **Trip**, invite members via QR code, link, or trip code. From then on, every photo captured through the in-app camera syncs to the shared trip gallery in real time — organized as a timeline, not a chat feed.

```text
                ┌───────────────────┐
                │     LIVE TRIP     │
                │    Shared Cloud   │
                └─────────┬─────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
        📱 A             📱 B             📱 C
          │               │               │
       Camera           Camera           Camera
          │               │               │
          └──────────── Photos ───────────┘
                          ↓
                   Live Trip Gallery
```

## How It Compares

A few apps already do parts of this well (Tripcast, TripMemo, PicTomo, Journi). Where LiveTrip aims to differentiate:

| | LiveTrip | Typical existing apps |
|---|---|---|
| Auto-sync from in-app camera | ✅ | Partial (some require manual upload) |
| Privacy-first (camera roll never auto-shared) | ✅ | Rarely explicit |
| Offline queue for spotty connections | ✅ planned | Rare |
| AI trip highlights / auto-video | ✅ planned | Only Journi (basic) |
| True offline P2P sync | ✅ v3 | None |

---

## ✨ Core Features

- **Real-time photo sharing** — capture with the LiveTrip camera, auto-added to the trip gallery
- **Group trips** — private trips with invite via QR code, link, or trip code
- **Live gallery** — photos appear as members capture them
- **Automatic timeline** — chronological memory of the trip (photographer, timestamp, location)
- **Location-based memories** — photos grouped by place, with permission
- **Privacy controls** — nothing from the camera roll is shared automatically; only photos taken through the LiveTrip camera enter the trip. Users control video sharing, location tagging, auto-download, upload quality, and mobile-data usage.

## 🧠 Future: AI Features (v3)

- **AI trip highlights** — best photos, group shots, scenic shots auto-selected
- **Automatic trip video** — AI-generated highlight reel with music
- **Smart photo organization** — classification by people, food, scenery, events
- **Person-based memories** — opt-in, consent-based face grouping

## 🌐 Offline Mode

Two distinct problems, solved differently:

1. **Spotty connection (the common case)** — photos are queued locally and auto-flushed to the cloud the moment any connection returns. This alone should cover most real trip scenarios (patchy hotel wifi, brief dead zones).
2. **Zero connectivity for extended periods (the rare case)** — true peer-to-peer sync over Wi-Fi Direct, Bluetooth, Nearby Connections, or WebRTC, so devices can exchange photos directly and sync to the cloud once anyone regains signal. This is a v3 feature — high effort, lower frequency of need.

```text
Local Photos → (device-to-device sync, if needed) → Cloud Sync → Complete Trip Album
```

---

## 🏗️ Architecture

```text
                  ┌─────────────────────┐
                  │      Mobile App     │
                  │   Android / iOS     │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │      API Server     │
                  │       FastAPI       │
                  └──────────┬──────────┘
                             │
             ┌───────────────┼───────────────┐
             │               │               │
             ▼               ▼               ▼
        Authentication    Trip Service    Realtime
             │               │               │
             └───────────────┼───────────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │       Database      │
                  │ PostgreSQL/Supabase │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │    Object Storage   │
                  │   Photos / Videos   │
                  └─────────────────────┘
```

## 🛠️ Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Mobile | **Flutter** | Single codebase for Android + iOS |
| Backend | **FastAPI** | Clean foundation for APIs and future AI services |
| Database | **Supabase + PostgreSQL** | Auth, database, storage, and realtime in one platform |
| Realtime | **Supabase Realtime** | Push new photos to connected devices instantly |
| Storage | **Supabase Storage** (or S3/Cloudflare R2 at scale) | Object storage for photos/videos, kept out of the DB |

## 📂 Project Structure

```text
livetrip/
├── mobile/
│   └── lib/
│       ├── camera/
│       ├── trips/
│       ├── gallery/
│       ├── profile/
│       ├── authentication/
│       └── services/
├── backend/
│   └── app/
│       ├── api/
│       ├── models/
│       ├── services/
│       ├── realtime/
│       └── main.py
├── ai/
│   ├── photo_classifier/
│   ├── highlights/
│   └── trip_video/
└── docs/
    ├── architecture.md
    └── api.md
```

## 🗃️ Data Model

```text
users            trips              trip_members       photos
├── id           ├── id             ├── id              ├── id
├── name         ├── name           ├── trip_id         ├── trip_id
├── email        ├── owner_id       ├── user_id         ├── user_id
├── profile_img  ├── invite_code    ├── role             ├── storage_url
└── created_at   ├── created_at     └── joined_at         ├── thumbnail_url
                 └── ended_at                             ├── latitude / longitude
                                                           ├── captured_at
                                                           └── created_at
```

## 🔄 Photo Sync Flow

```text
Take Photo → Save Local Copy → Generate Thumbnail → Upload
    → Create Photo Record → Realtime Event → Connected Devices → Gallery
```

---

## ⚡ Roadmap

**MVP**
- [ ] Auth (register/login)
- [ ] Create / join trip (QR, link, code)
- [ ] Trip members list
- [ ] In-app camera + upload
- [ ] Shared gallery with realtime sync
- [ ] Photographer attribution
- [ ] Basic photo deletion
- [ ] Privacy controls

**v2**
- [ ] Video sharing
- [ ] Offline queue with auto-flush
- [ ] Location-based clustering
- [ ] Trip timeline UI
- [ ] Background upload + compression

**v3**
- [ ] AI photo highlights
- [ ] AI-generated trip video
- [ ] Smart photo classification
- [ ] Consent-based face grouping
- [ ] Offline peer-to-peer sync

---

## ⚠️ Known Technical Challenges

The gallery UI is the easy part. The hard parts:

1. Reliable realtime sync at group scale
2. Large photo/video uploads on mobile data
3. Mobile background execution limits
4. Battery and data consumption
5. Offline sync and conflict resolution
6. Storage cost at scale

**Storage gut-check:** 50 people × 500 photos × 5MB average ≈ **125GB per trip**. Compression, thumbnails, and storage lifecycle policies matter from day one, not as a later optimization.

## 🔒 Security

- Strong transport encryption, secure auth, signed upload URLs
- Trip-level access control — users only see photos from trips they belong to
- Private storage buckets, rate limiting, abuse prevention
- Full photo and account deletion support

## 🎯 Use Cases

Travel • Weddings • Birthdays • College events • Treks • Corporate events • Concerts

## 💰 Possible Business Model

- **Free** — limited storage, small groups, basic sync
- **Premium** — large storage, bigger groups, 4K media, AI highlights/video
- **Event plans** — for weddings, tour operators, colleges, corporate events

---

## Getting Started

```bash
git clone https://github.com/<your-username>/livetrip.git
cd livetrip
```

Backend setup and mobile setup instructions go here once the MVP scaffold is in place.

## 🧪 Status

🟡 **Concept / Early Development** — building toward an MVP that proves: create trip → join trip → capture photo → upload → realtime sync → photo appears on other devices.

## 🤝 Contributing

```bash
git checkout -b feature/new-feature
git commit -m "Add new feature"
git push origin feature/new-feature
```

Then open a Pull Request.

## 📄 License

To be finalized before public release (MIT recommended for an early-stage open project).

---

> **Don't share memories one by one. Experience them together.**
> **LiveTrip — One trip. Everyone's camera. One shared memory.**
