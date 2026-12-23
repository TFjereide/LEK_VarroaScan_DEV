# LEK-VarroaScan

LEK-VarroaScan is a web application for collecting and reviewing images of honeybee hive bottom boards (_bunnbrett_) for Varroa mite monitoring. Beekeepers can upload or capture images, which are stored and processed using AI-assisted detection to identify potential Varroa mites. The application also provides an administrative interface for managing submissions and reviewing detection results.

## Tech Stack

- **Framework:** Next.js 16, React 19, TypeScript
- **Styling:** Tailwind CSS 4
- **Backend:** Supabase (database, authentication and storage)
- **AI:** Roboflow (object detection)
- **Testing:** Vitest
- **Deployment:** Vercel

## Getting Started

### Requirements

- Node.js
- npm
- Supabase project
- Roboflow API access

### Installation

bash

```
# Clone repository
git clone https://github.com/TFjereide/LEK_VarroaScan_DEV.git

cd LEK_VarroaScan_DEV

# Install dependencies
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

env

```
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=

# Roboflow
ROBOFLOW_API_KEY=
ROBOFLOW_ENDPOINT=
ROBOFLOW_MODEL_ID=

# Configuration
DETECTOR=roboflow
NEXT_PUBLIC_APP_ENV=development
NEXT_PUBLIC_APP_VERSION=
```

Keep all secret keys out of version control. In particular, `ROBOFLOW_API_KEY` must only be used server-side.

### Database Setup

Configure your Supabase project and apply the migrations located in:

text

```
supabase/migrations/
```

The application also requires the `varroa-submissions` storage bucket.

### Run Locally

bash

```
npm run dev
```

Open http://localhost:3000.

## Available Scripts

|Command|Description|
|---|---|
|`npm run dev`|Start development server|
|`npm run build`|Build for production|
|`npm run start`|Start production server|
|`npm run lint`|Run ESLint|
|`npm run typecheck`|Run TypeScript checks|
|`npm run test`|Run Vitest|

## Project Structure

text

```
├── public/                 # Static assets and PWA resources
├── src/
│   ├── app/                # Next.js routes and pages
│   ├── components/         # Reusable UI components
│   └── lib/
│       ├── auth/           # Authentication and authorization
│       ├── roboflow/       # AI detection integration
│       ├── submissions/    # Submission logic
│       ├── supabase/       # Supabase configuration
│       ├── varroaSubmissionsDb.ts
│       └── varroaWorkflow.ts
├── supabase/
│   └── migrations/         # Database migrations
├── package.json
└── README.md
```

## AI Detection

Image analysis is handled through a detector abstraction, currently configured to use Roboflow.

The detector returns potential mite detections, confidence scores and estimated counts. Detection thresholds are configurable and should be considered experimental until validated against manually reviewed images.

## Deployment

The application is configured for Next.js deployment on Vercel.

Make sure all required environment variables are configured in the deployment environment and that the Supabase database and storage bucket are properly initialized.