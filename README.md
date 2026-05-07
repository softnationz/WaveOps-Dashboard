# WaveOps Dashboard

A real-time GitHub repository management dashboard built with Next.js that provides comprehensive insights into issues, pull requests, contributors, and project metrics.

## 📋 Overview

WaveOps Dashboard is a modern web application that integrates with the GitHub API to deliver a centralized view of your repository's health and activity. It tracks open issues, monitors stale items, manages contributor points, and provides PR status updates—all in a clean, responsive interface.

## ✨ Features

- **📊 Issue Tracking**: View all open issues with real-time updates
- **⚠️ Stale Alerts**: Identify issues that haven't been updated recently
- **🏆 Points System**: Track contributor points based on issue labels (e.g., `points:3`)
- **🔄 PR Management**: Monitor open pull requests and their status
- **👥 Contributor Insights**: View contributor statistics and activity
- **⚡ Real-time Updates**: Powered by SWR for automatic data revalidation
- **🎨 Responsive Design**: Clean, modern UI that works on all devices

## 🏗️ Architecture

### Technology Stack

- **Framework**: [Next.js 14](https://nextjs.org/) - React framework with SSR and API routes
- **UI Library**: [React 18](https://react.dev/) - Component-based UI
- **Data Fetching**: [SWR 2](https://swr.vercel.app/) - React Hooks for data fetching with caching
- **API Integration**: GitHub REST API v3
- **Styling**: CSS Modules with global styles

### Project Structure

```
waveops-dashboard/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── ContributorView.js
│   │   ├── IssueList.js
│   │   ├── Layout.js
│   │   ├── PointsTable.js
│   │   ├── PRStatus.js
│   │   └── StaleAlerts.js
│   ├── hooks/              # Custom React hooks
│   │   ├── useContributors.js
│   │   └── useIssues.js
│   ├── pages/              # Next.js pages and API routes
│   │   ├── api/           # Backend API endpoints
│   │   │   ├── contributors.js
│   │   │   ├── issues.js
│   │   │   └── prs.js
│   │   ├── _app.js        # App wrapper
│   │   ├── index.js       # Dashboard home
│   │   ├── contributors.js
│   │   └── prs.js
│   ├── services/          # External service integrations
│   │   └── github.js      # GitHub API client
│   └── styles/            # Global styles
│       └── globals.css
├── .env.local             # Environment variables
├── next.config.js         # Next.js configuration
└── package.json           # Dependencies and scripts
```

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Dashboard   │  │ Contributors │  │     PRs      │      │
│  │    Page      │  │     Page     │  │    Page      │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                  │                  │              │
│         └──────────────────┼──────────────────┘              │
│                            │                                 │
│  ┌─────────────────────────▼──────────────────────────┐     │
│  │           Custom Hooks (SWR-powered)               │     │
│  │  useIssues() | useContributors() | usePRs()       │     │
│  └─────────────────────────┬──────────────────────────┘     │
└────────────────────────────┼────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                      API Layer (Next.js)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ /api/issues  │  │/api/contributors│ │  /api/prs   │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         └──────────────────┼──────────────────┘              │
└────────────────────────────┼────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                    Service Layer                             │
│              GitHub API Client (github.js)                   │
│  fetchIssues() | fetchPRs() | fetchContributors()           │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                   GitHub REST API                            │
│              https://api.github.com                          │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

1. **Client Request**: User navigates to a page (e.g., Dashboard)
2. **Hook Invocation**: Page component calls custom hook (e.g., `useIssues()`)
3. **SWR Caching**: SWR checks cache and makes API request if needed
4. **API Route**: Request hits Next.js API route (`/api/issues`)
5. **Service Layer**: API route calls GitHub service function
6. **GitHub API**: Service makes authenticated request to GitHub
7. **Response Chain**: Data flows back through layers with error handling
8. **UI Update**: Component re-renders with fresh data

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm/yarn
- GitHub Personal Access Token with `repo` scope
- A GitHub repository to monitor

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd waveops-dashboard
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   
   Create a `.env.local` file in the root directory:
   ```env
   GITHUB_TOKEN=your_github_personal_access_token
   GITHUB_REPO=owner/repository-name
   ```

   To generate a GitHub token:
   - Go to GitHub Settings → Developer settings → Personal access tokens
   - Generate new token with `repo` scope
   - Copy the token to your `.env.local` file

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000)

### Production Build

```bash
npm run build
npm start
```

## 💻 Code Examples

### Custom Hook with SWR

```javascript
// src/hooks/useIssues.js
import useSWR from 'swr';

const fetcher = (url) => fetch(url).then((r) => r.json());

export function useIssues() {
  const { data, error, isLoading } = useSWR('/api/issues', fetcher, {
    refreshInterval: 60000, // Refresh every 60 seconds
  });

  return {
    issues: data || [],
    error,
    isLoading,
  };
}
```

### GitHub Service Integration

```javascript
// src/services/github.js
const BASE = "https://api.github.com";

const headers = () => ({
  Authorization: `Bearer ${process.env.GITHUB_TOKEN}`,
  Accept: "application/vnd.github+json",
});

export async function fetchIssues(repo) {
  const res = await fetch(
    `${BASE}/repos/${repo}/issues?state=open&per_page=100`,
    { headers: headers() }
  );
  
  if (!res.ok) throw new Error("Failed to fetch issues");
  return res.json();
}
```

### Points Calculation Component

```javascript
// src/components/PointsTable.js
function extractPoints(issue) {
  const label = issue.labels?.find((l) => l.name.startsWith("points:"));
  return label ? parseInt(label.name.split(":")[1], 10) : 0;
}

export default function PointsTable({ issues }) {
  const totals = {};
  
  for (const issue of issues) {
    const assignee = issue.assignee?.login;
    if (!assignee) continue;
    totals[assignee] = (totals[assignee] ?? 0) + extractPoints(issue);
  }

  const rows = Object.entries(totals).sort((a, b) => b[1] - a[1]);
  
  return (
    <table>
      <thead>
        <tr><th>Contributor</th><th>Points</th></tr>
      </thead>
      <tbody>
        {rows.map(([login, pts]) => (
          <tr key={login}>
            <td>{login}</td>
            <td>{pts}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

### API Route Handler

```javascript
// src/pages/api/issues.js
import { fetchIssues } from "../../services/github";

export default async function handler(req, res) {
  try {
    const data = await fetchIssues(process.env.GITHUB_REPO);
    res.status(200).json(data);
  } catch (e) {
    res.status(500).json({ error: e.message });
  }
}
```

## 🎯 Key Features Explained

### Points System

The dashboard tracks contributor points using GitHub issue labels:
- Add labels like `points:1`, `points:3`, `points:5` to issues
- Points are automatically calculated per assignee
- Leaderboard shows top contributors by points

### Stale Issue Detection

Issues are flagged as stale based on their last update time, helping teams:
- Identify forgotten or blocked work
- Prioritize issue triage
- Maintain repository health

### Real-time Updates

SWR provides:
- Automatic revalidation on focus
- Periodic background updates
- Optimistic UI updates
- Built-in error retry logic

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GITHUB_TOKEN` | GitHub Personal Access Token | Yes |
| `GITHUB_REPO` | Repository in format `owner/repo` | Yes |

### SWR Configuration

Customize data fetching behavior in hook files:

```javascript
useSWR('/api/issues', fetcher, {
  refreshInterval: 60000,      // Auto-refresh interval (ms)
  revalidateOnFocus: true,     // Revalidate when window gains focus
  revalidateOnReconnect: true, // Revalidate on network reconnect
});
```

## 📦 Dependencies

- **next**: ^14.2.3 - React framework
- **react**: ^18.3.1 - UI library
- **react-dom**: ^18.3.1 - React DOM renderer
- **swr**: ^2.2.5 - Data fetching and caching

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is private and proprietary.

## 🐛 Troubleshooting

### Common Issues

**Issue**: "Failed to fetch issues" error
- **Solution**: Verify your `GITHUB_TOKEN` has correct permissions and is valid

**Issue**: No data showing on dashboard
- **Solution**: Check that `GITHUB_REPO` is in correct format (`owner/repo`)

**Issue**: Rate limit errors
- **Solution**: GitHub API has rate limits. Authenticated requests get 5,000/hour

## 📞 Support

For issues and questions, please open an issue in the repository.

---

Built with ❤️ using Next.js and React
