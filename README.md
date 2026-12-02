# Here&Hear — Web Frontend

A location-based voice messaging and social platform that lets users discover, share, and listen to content associated with nearby places. This repository contains the web frontend (HEARO-FE).

## Overview

Here&Hear connects digital messages with physical locations. Users can create text or voice posts, explore nearby content, and receive audio messages through a proximity-based listening mode. The interface includes adjustable text sizes and text-to-speech playback to support different interaction preferences.

## Key Features

| Feature | Frontend implementation |
| --- | --- |
| Location-based discovery | Browser geolocation, Kakao Maps reverse geocoding, nearby-post retrieval, and manual location refresh |
| Proximity-based listening | Server-Sent Events (SSE) subscription with an adjustable 50–200 m radius and attempted automatic audio playback |
| Voice posts | Microphone recording with the MediaRecorder API, recording preview, and multipart audio upload request |
| Text posts | JSON requests with coordinates, category, anonymity, visibility, and duration fields |
| Social interaction | Nearby content feed and optimistic like updates with rollback on request failure |
| Personal timeline | API-backed activity records and statistics, with sample-data fallback |
| Accessibility | Five root font-size settings and Korean text-to-speech fallback when recorded audio is unavailable in the relevant playback views |
| Account access | Login, signup, email availability check, form validation, bearer-token API requests, and logout handling on authenticated HTTP 401 responses |

## Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | Next.js 14.2.16 (App Router), React 18, TypeScript |
| UI | Tailwind CSS, shadcn/ui, Radix UI, Lucide React |
| State management | React Context, hooks |
| Forms | React Hook Form, Zod |
| Location | Browser Geolocation API, Kakao Maps JavaScript SDK |
| Audio | MediaRecorder, Web Speech API, HTML Audio |
| Networking | Fetch API, REST, EventSource (SSE) |
| Deployment configuration | Bitbucket Pipelines, AWS S3, Amazon CloudFront |

## Frontend Architecture

```mermaid
flowchart TD
    UI[Next.js and React UI] --> Context[React Context providers]
    Context --> Auth[Authentication state]
    Context --> Location[Location state]
    Context --> Access[Font-size preferences]
    Location --> Geo[Browser Geolocation and Kakao Maps]
    UI --> REST[Shared fetch wrapper]
    Auth --> REST
    Location --> REST
    REST --> BE[External backend API]
    UI --> SSE[EventSource listening mode]
    Location --> SSE
    SSE --> BE
    UI --> Audio[MediaRecorder and browser audio APIs]
```

The frontend uses separate context providers for authentication, location and font-size preferences. REST requests use a shared fetch wrapper; the listening view establishes a separate SSE connection. The backend implementation is outside this repository.

### Proximity-Based Listening

1. Obtain the current location using the browser Geolocation API.
2. Select a listening radius between 50 and 200 meters (100 meters by default).
3. Fetch the initial list of nearby voice messages when listening begins.
4. Open an SSE connection using the location and selected radius.
5. Add incoming `audio` events to the message list and attempt audio playback if an audio URL is present.
6. Close the connection when the listening view is unmounted or its subscription parameters change.

This is a foreground, server-assisted proximity subscription, not an operating-system background geofencing service. Browser autoplay rules can prevent automatic playback.

### API Integration

The following routes are referenced by the main frontend components. The table documents client requests, not verified server contracts.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/auth/check-email` | Check email availability |
| POST | `/auth/signup` | Create an account |
| POST | `/auth/login` | Sign in |
| PUT | `/user/location` | Send location coordinates |
| POST | `/entry/text/read` | Retrieve nearby text entries |
| POST | `/entry/text` | Create a text entry |
| POST | `/entry/audio` | Submit an audio recording |
| POST | `/entry/{id}/likes` | Toggle a like |
| GET | `/entry/voice/nearby` | Retrieve nearby voice messages |
| GET | `/sse` | Subscribe to audio events |
| GET | `/user/timeline` | Retrieve timeline records and statistics |
| GET | `/audio/{audioUrl}` | Retrieve an audio file |

## Project Structure

```text
app/
  auth/page.tsx              Login and signup
  layout.tsx                 Root providers and map SDK
  page.tsx                   Application entry point
components/
  voice-message-app.tsx      Main application and navigation
  auth-context.tsx           Authentication state
  location-context.tsx       Geolocation and address lookup
  accessibility-context.tsx  Font-size state
  home-content.tsx           Nearby feed and likes
  geofencing-listener.tsx    SSE listening and playback
  create-content-modal.tsx   Text and voice post creation
  personal-timeline.tsx      Activity history and playback
  location-map.tsx           Map component
  ui/                        Reusable UI primitives
lib/
  api.ts                     Shared API request wrapper
  utils.ts                   UI utilities
styles/                      Global styles
public/                      Static assets
next.config.js               Static export configuration
bitbucket-pipelines.yml      Manual deployment pipeline
```

## Getting Started

Prerequisites: Node.js and npm (the included deployment pipeline uses Node.js 18; use a supported Node.js release compatible with the dependencies).

1. Clone this repository and install dependencies.

```bash
git clone https://github.com/minseoooooo/HEARO-FE.git
cd HEARO-FE
npm ci
```

2. Create `.env.local` in the project root with a Kakao Maps JavaScript app key authorized for your development origin.

```dotenv
NEXT_PUBLIC_KAKAO_MAP_KEY=your_kakao_javascript_app_key
```

This browser-facing variable is public by design. Do not place private server credentials in `NEXT_PUBLIC_` variables. The backend base URL is currently embedded in the source; a reachable compatible backend and appropriate CORS configuration are required for integrated features. Use localhost or HTTPS for browser microphone and location permissions.

3. Start the development server.

```bash
npm run dev
```

Open `http://localhost:3000`.

4. Build the static site.

```bash
npm run build
```

The Next.js configuration exports the static site to `out/`.

## Deployment Configuration

The repository includes a manually triggered Bitbucket pipeline that injects the public map key, installs dependencies, builds the static export, synchronizes it to an S3 bucket, and invalidates the CloudFront cache. AWS credentials and deployment identifiers must be configured in the CI environment. The pipeline configuration is present; deployment execution and current availability have not been verified.

## Project Status and Limitations

- The frontend is a prototype with an external backend dependency. Backend authentication, geospatial filtering, and data persistence cannot be verified from this repository alone.
- The timeline may display sample records when its API fails; the map-oriented timeline view is a placeholder rather than a complete geographic visualization. Comments and non-public post visibility options are not fully implemented.
- The audio upload wrapper needs multipart header handling; browser recording, SSE error recovery, playback, and location-permission behavior need integration testing.
- Before production use, review token storage and logging, location-data handling, backend authorization, dependency updates, and build-time type checking. The current build configuration bypasses lint and TypeScript build errors.

## Development Note

The original repository documentation references Lovable, and the application metadata references v0. This README describes the checked-in implementation rather than implying that every component was written manually or by a single contributor.
