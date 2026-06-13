# DeltaTrade Journal - Professional Analytics Portal

DeltaTrade Journal is a sleek, modern, and high-performance client-side trading journal web application. Built for professional traders, it combines high-fidelity calculations, interactive performance metrics, and a beautiful cyberpunk dark UI theme.

All data, including comments, trading tags, and uploaded chart screenshots, is stored **natively and permanently** on your own device using browser `IndexedDB` storage, providing virtually unlimited storage capacity with absolute privacy.

---

## 🚀 Key Features

*   **Sleek Cyberpunk Theme**: Tailored glassmorphism UI with neon indicators (cyan, purple, trading green, and red).
*   **Simplified Inputs**: Logs trades with just **Entry Price ($)** and **Profit Price ($)** (Exit Price).
*   **Automatic Calculations**: Auto-calculates net trade gains, win-rates, profit factors, averages, and net executed volumes.
*   **Interactive Analytics & Charts**:
    *   *Equity Curve*: Chronological cumulative balance graph.
    *   *Outcome Doughnut*: Visual ratio of Win vs. Loss vs. Break-Even vs. Hedge.
    *   *Instrument Performance*: Bar chart displaying net gains per asset.
    *   *Strategy Win-Rates*: Horizontal bar chart plotting profitability per setup.
*   **Performance Calendar**: Monthly calendar tracking daily P&L blocks with color-coded alerts and click-to-manage summary lists.
*   **Searchable Ledger**: Column-sortable table with advanced query filters (symbol, strategy, status, and date range).
*   **Screenshot Gallery**: Preview grids for your trade chart screenshots with a detailed sidebar lightbox viewer.
*   **Advanced Data Controls**: Full options to export database backups (JSON), restore logs, download report spreadsheets (CSV), or wipe database records.
*   **Persistent Storage**: Requests persistent quota authorization from your browser on launch to guarantee logs are never cleared.
*   **PWA Supported**: Optimized to install directly onto your mobile phone or desktop as a standalone app.

---

## 📱 Running DeltaTrade as an App (PWA)

DeltaTrade is configured as a **Progressive Web App (PWA)**. Once you deploy it to a secure connection (`https://`), you do **NOT** need to build a native APK. You can install it directly from your web browser:

### Installing on Mobile (Android / iOS)
1.  Open the deployed URL (e.g., your GitHub Pages URL) in **Google Chrome** (Android) or **Safari** (iOS).
2.  **Android**: A prompt stating "Add DeltaTrade to Home Screen" or "Install App" will slide up. If not, tap the three dots menu (⋮) in the top-right and select **Install App**.
3.  **iOS**: Tap the **Share** button (box with an up arrow) at the bottom of Safari and select **Add to Home Screen**.
4.  The journal will now launch in standalone, full-screen mode from your app drawer without web URL bars.

### Installing on Desktop (Windows / Mac)
1.  Open the deployed URL in Google Chrome or Microsoft Edge.
2.  Click the **Install App** button on the top-right header, or look for the computer-monitor icon with a down arrow inside the address bar.
3.  Click **Install**. It will run in its own clean window.

---

## 🌐 How to Deploy for Free

Since DeltaTrade runs entirely in the browser (client-side), you can host it for free on static hosting sites. Here are the two easiest methods:

### Method 1: Deploy on GitHub Pages (Recommended)
Since you already have Git initialized in this folder, you can configure GitHub to automatically build and host the site:

1.  Push your code to a new GitHub repository:
    ```bash
    git branch -M main
    git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME.git
    git push -u origin main
    ```
2.  Go to your repository page on GitHub.
3.  Click **Settings** (gear icon) in the top tab menu.
4.  Select **Pages** from the left-hand navigation sidebar.
5.  Under **Build and deployment > Branch**:
    *   Change Source to **Deploy from a branch**.
    *   Select the **`main`** branch.
    *   Set folder path to **`/ (root)`**.
    *   Click **Save**.
6.  Wait 1–2 minutes. GitHub will provide you with a live secure link (e.g., `https://username.github.io/repo-name`).

### Method 2: Deploy on Vercel (Drag-and-Drop)
If you want to deploy without git commands:

1.  Go to [Vercel](https://vercel.com/) and log in (or create a free account).
2.  Navigate to the Vercel dashboard and click **Add New > Project**.
3.  You can connect your GitHub account to import the repository directly, OR use the drag-and-drop feature:
    *   Drag your local `TRADING JOURNAL` folder directly into Vercel's upload dropzone.
4.  Vercel will build it and give you a secure live URL in less than 30 seconds.
