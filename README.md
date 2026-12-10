# Folio
Folio Launcher
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Privacy Policy — Folio Launcher</title>
  <meta name="description" content="Privacy Policy for Folio Launcher by Echivalry. Local-first Android home screen with zero ads, zero tracking, and no external user-data servers." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700;800;900&family=Barlow+Semi+Condensed:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #F8F6F2;
      --surface: #EFECE6;
      --surface-elevated: #FFFFFF;
      --ink: #19181D;
      --ink-muted: #56535E;
      --outline: rgba(25, 24, 29, 0.12);

      --lilac: #DED3FC;
      --on-lilac: #23164B;
      --sage: #B4DFBC;
      --on-sage: #12361B;
      --terracotta: #F5B78E;
      --on-terracotta: #461E06;

      --font-display: 'Barlow Condensed', -apple-system, BlinkMacSystemFont, sans-serif;
      --font-body: 'Barlow Semi Condensed', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #141219;
        --surface: #1E1B26;
        --surface-elevated: #262230;
        --ink: #F3EFF7;
        --ink-muted: #B6B0C2;
        --outline: rgba(243, 239, 247, 0.14);

        --lilac: #392B63;
        --on-lilac: #EAE2FF;
        --sage: #1E4429;
        --on-sage: #C8F2D0;
        --terracotta: #5A2E14;
        --on-terracotta: #FFDCC6;
      }
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg);
      color: var(--ink);
      font-family: var(--font-body);
      font-size: 17px;
      line-height: 1.55;
      -webkit-font-smoothing: antialiased;
      padding: 32px 20px 64px;
    }

    .container {
      max-width: 780px;
      margin: 0 auto;
    }

    /* Editorial Masthead */
    header.masthead {
      display: flex;
      flex-direction: column;
      gap: 16px;
      padding-bottom: 28px;
      border-bottom: 1.5px solid var(--outline);
      margin-bottom: 28px;
    }

    .brand-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
    }

    .brand-badge {
      display: inline-flex;
      align-items: center;
      gap: 10px;
    }

    .brand-mark {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      background: var(--surface);
      border: 1px solid var(--outline);
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }

    .brand-name {
      font-family: var(--font-display);
      font-weight: 800;
      font-size: 20px;
      letter-spacing: 0.04em;
      text-transform: uppercase;
    }

    .pill-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .pill {
      display: inline-flex;
      align-items: center;
      padding: 4px 12px;
      border-radius: 999px;
      font-family: var(--font-display);
      font-size: 13px;
      font-weight: 800;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      background: var(--surface);
      border: 1px solid var(--outline);
      color: var(--ink);
    }

    .pill.accent {
      background: var(--sage);
      color: var(--on-sage);
      border-color: transparent;
    }

    h1 {
      font-family: var(--font-display);
      font-weight: 900;
      font-size: clamp(44px, 8vw, 68px);
      line-height: 0.95;
      letter-spacing: -0.02em;
      text-transform: uppercase;
    }

    .lead {
      font-size: 19px;
      font-weight: 500;
      color: var(--ink-muted);
      max-width: 66ch;
    }

    /* 3 Sculpted Summary Pods */
    .pods-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 28px;
    }

    .pod {
      border-radius: 26px;
      padding: 18px 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 6px;
    }

    .pod.lilac {
      background: var(--lilac);
      color: var(--on-lilac);
    }

    .pod.sage {
      background: var(--sage);
      color: var(--on-sage);
    }

    .pod.terracotta {
      background: var(--terracotta);
      color: var(--on-terracotta);
    }

    .pod-eyebrow {
      font-family: var(--font-display);
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 0.07em;
      text-transform: uppercase;
      opacity: 0.78;
    }

    .pod-value {
      font-family: var(--font-display);
      font-size: 28px;
      font-weight: 900;
      line-height: 1.05;
      text-transform: uppercase;
    }

    .pod-desc {
      font-size: 14px;
      font-weight: 500;
      opacity: 0.86;
      line-height: 1.35;
    }

    /* Policy Section Cards */
    main {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    section.card {
      background: var(--surface);
      border: 1px solid var(--outline);
      border-radius: 26px;
      padding: 24px;
    }

    .section-header {
      display: flex;
      align-items: baseline;
      gap: 12px;
      margin-bottom: 12px;
    }

    .section-num {
      font-family: var(--font-display);
      font-weight: 900;
      font-size: 15px;
      letter-spacing: 0.06em;
      padding: 3px 10px;
      border-radius: 999px;
      background: var(--ink);
      color: var(--bg);
      flex-shrink: 0;
    }

    h2 {
      font-family: var(--font-display);
      font-weight: 800;
      font-size: 26px;
      line-height: 1.1;
      text-transform: uppercase;
      letter-spacing: -0.01em;
    }

    p + p {
      margin-top: 12px;
    }

    ul.policy-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 12px;
      margin-top: 14px;
    }

    ul.policy-list li {
      background: var(--surface-elevated);
      border: 1px solid var(--outline);
      border-radius: 18px;
      padding: 14px 16px;
    }

    .item-title {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      font-weight: 700;
      font-size: 17px;
      margin-bottom: 4px;
    }

    code.perm {
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 12px;
      font-weight: 600;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--surface);
      border: 1px solid var(--outline);
      color: var(--ink-muted);
    }

    .tag-optional {
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--lilac);
      color: var(--on-lilac);
    }

    .item-body {
      color: var(--ink-muted);
      font-size: 16px;
    }

    .contact-box {
      margin-top: 14px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      justify-content: space-between;
      background: var(--surface-elevated);
      border: 1px solid var(--outline);
      border-radius: 18px;
      padding: 16px 18px;
    }

    .contact-meta {
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .contact-label {
      font-family: var(--font-display);
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 0.07em;
      text-transform: uppercase;
      color: var(--ink-muted);
    }

    .contact-value {
      font-weight: 700;
      font-size: 18px;
    }

    a.email-btn {
      display: inline-flex;
      align-items: center;
      padding: 10px 18px;
      border-radius: 999px;
      background: var(--ink);
      color: var(--bg);
      text-decoration: none;
      font-weight: 700;
      font-size: 15px;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }

    a.email-btn:hover {
      opacity: 0.88;
      transform: translateY(-1px);
    }

    footer {
      margin-top: 32px;
      padding-top: 20px;
      border-top: 1.5px solid var(--outline);
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
      font-size: 14px;
      color: var(--ink-muted);
    }

    @media (max-width: 640px) {
      .pods-grid {
        grid-template-columns: 1fr;
      }
      section.card {
        padding: 20px 16px;
      }
    }

    @media print {
      body {
        background: #FFFFFF;
        color: #000000;
        padding: 0;
      }
      section.card, ul.policy-list li {
        break-inside: avoid;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="masthead">
      <div class="brand-row">
        <div class="brand-badge">
          <div class="brand-mark" aria-hidden="true">
            <!-- Sculpted Folded F Mark -->
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <path d="M6 4.5C6 3.67 6.67 3 7.5 3H18.5C19.33 3 20 3.67 20 4.5V6.5C20 7.33 19.33 8 18.5 8H11V10.5H16.5C17.33 10.5 18 11.17 18 12V13.5C18 14.33 17.33 15 16.5 15H11V19.5C11 20.33 10.33 21 9.5 21H7.5C6.67 21 6 20.33 6 19.5V4.5Z" fill="#19181D"/>
              <path d="M11 3H18.5C19.33 3 20 3.67 20 4.5V6.5C20 7.33 19.33 8 18.5 8H11V3Z" fill="#E69D6C"/>
              <path d="M11 10.5H16.5C17.33 10.5 18 11.17 18 12V13.5C18 14.33 17.33 15 16.5 15H11V10.5Z" fill="#95CFA1"/>
            </svg>
          </div>
          <span class="brand-name">Folio Launcher • Echivalry</span>
        </div>

        <div class="pill-group">
          <span class="pill accent">Zero Ads</span>
          <span class="pill">Effective: 10 Dec 2026</span>
        </div>
      </div>

      <h1>Privacy Policy</h1>
      <p class="lead">
        Folio Launcher (&ldquo;Folio&rdquo;, &ldquo;we&rdquo;, &ldquo;our&rdquo;, or &ldquo;us&rdquo;) is an Android home screen replacement built around a local-first privacy architecture. We do not operate external user-data servers, display advertisements, or integrate third-party analytics or behavioral tracking SDKs.
      </p>
    </header>

    <div class="pods-grid" aria-label="Privacy highlights">
      <div class="pod lilac">
        <span class="pod-eyebrow">Data Architecture</span>
        <span class="pod-value">Local-First</span>
        <span class="pod-desc">Notifications, calendar events, and apps stay on your device.</span>
      </div>
      <div class="pod sage">
        <span class="pod-eyebrow">Monetization</span>
        <span class="pod-value">Zero Ads</span>
        <span class="pod-desc">No ad networks, data brokers, or tracking identifiers.</span>
      </div>
      <div class="pod terracotta">
        <span class="pod-eyebrow">Permissions</span>
        <span class="pod-value">User-Controlled</span>
        <span class="pod-desc">Every live feed permission is optional and revocable anytime.</span>
      </div>
    </div>

    <main>
      <section class="card" id="local-processing">
        <div class="section-header">
          <span class="section-num">01</span>
          <h2>Information Processed Locally on Your Device</h2>
        </div>
        <p>
          To function as an Android launcher and personal dashboard, Folio accesses certain information on your device. Except for the specific third-party requests described in Section 02, this information is processed strictly locally on your phone and is never transmitted to Echivalry or any external server:
        </p>

        <ul class="policy-list">
          <li>
            <div class="item-title">
              <span>Installed Applications</span>
              <code class="perm">QUERY_ALL_PACKAGES</code>
            </div>
            <p class="item-body">
              Folio queries the list of launchable applications installed on your device to populate the app drawer, organize apps by category, and let you pin app shortcuts to custom screens.
            </p>
          </li>

          <li>
            <div class="item-title">
              <span>Notifications</span>
              <code class="perm">BIND_NOTIFICATION_LISTENER_SERVICE</code>
              <span class="tag-optional">Optional</span>
            </div>
            <p class="item-body">
              If you grant Notification Access, Folio reads active system notifications locally to display live alerts, media playback controls, active timers, navigation updates, chat messages, unread primary email notifications, and same-day delivery or travel cards.
            </p>
          </li>

          <li>
            <div class="item-title">
              <span>Calendar Events</span>
              <code class="perm">READ_CALENDAR</code>
              <span class="tag-optional">Optional</span>
            </div>
            <p class="item-body">
              If you grant Calendar permission, Folio reads events from your device&rsquo;s visible calendars (including events automatically synced from Gmail to Google Calendar) to display upcoming appointments and surface meeting or ticket links.
            </p>
          </li>

          <li>
            <div class="item-title">
              <span>Email Account Labels</span>
              <code class="perm">AccountManager</code>
            </div>
            <p class="item-body">
              Folio checks visible email addresses registered on your device solely to let you filter which accounts appear in the Comms Hub. Folio never accesses your email passwords or mailbox contents.
            </p>
          </li>

          <li>
            <div class="item-title">
              <span>App Usage Statistics</span>
              <code class="perm">PACKAGE_USAGE_STATS</code>
              <span class="tag-optional">Optional</span>
            </div>
            <p class="item-body">
              If you grant Usage Access, Folio reads local screen-time summaries to display your daily digital balance in the Pulse &amp; Play hub.
            </p>
          </li>

          <li>
            <div class="item-title">
              <span>Coarse Location</span>
              <code class="perm">ACCESS_COARSE_LOCATION</code>
              <span class="tag-optional">Optional</span>
            </div>
            <p class="item-body">
              If you grant approximate location permission, Folio uses your coarse coordinates solely to fetch local weather conditions for the Dashboard.
            </p>
          </li>
        </ul>
      </section>

      <section class="card" id="third-party">
        <div class="section-header">
          <span class="section-num">02</span>
          <h2>Third-Party Services &amp; Network Requests</h2>
        </div>
        <p>
          Folio makes external network connections only for the following two features:
        </p>

        <ul class="policy-list">
          <li>
            <div class="item-title">
              <span>Weather Forecasts (Open-Meteo)</span>
              <code class="perm">api.open-meteo.com</code>
            </div>
            <p class="item-body">
              When approximate location permission is enabled, Folio sends your coarse latitude and longitude coordinates to the Open-Meteo API to retrieve current temperature and weather conditions. No account identifiers, device IDs, or personal details are sent with these requests.
            </p>
          </li>

          <li>
            <div class="item-title">
              <span>Optional In-App Purchases (Google Play Billing)</span>
              <code class="perm">Google Play Services</code>
            </div>
            <p class="item-body">
              If you choose to purchase the optional <strong>Folio Pro</strong> upgrade, payment processing and purchase verification are handled directly by Google Play Services in accordance with Google&rsquo;s Privacy Policy. Echivalry does not receive or store your payment card or billing address details; Google Play provides only a purchase status token so Folio can unlock Pro features on your device.
            </p>
          </li>
        </ul>
      </section>

      <section class="card" id="storage-control">
        <div class="section-header">
          <span class="section-num">03</span>
          <h2>Data Storage, Retention &amp; Control</h2>
        </div>
        <p>
          <strong>Local Storage:</strong> Your screen configurations, appearance settings, pinned contacts, and temporary daily glance items are stored locally in Android&rsquo;s private application storage (<code>SharedPreferences</code>).
        </p>
        <p>
          <strong>Revoking Permissions &amp; Deleting Data:</strong> You can revoke any optional permission (Location, Calendar, Notification Access, or Usage Access) at any time in your device&rsquo;s <strong>Android Settings</strong>. You can permanently delete all locally stored Folio data by clearing the app&rsquo;s storage in <strong>Android Settings &rarr; Apps &rarr; Folio Launcher &rarr; Storage</strong> or by uninstalling Folio Launcher.
        </p>
      </section>

      <section class="card" id="children">
        <div class="section-header">
          <span class="section-num">04</span>
          <h2>Children&rsquo;s Privacy</h2>
        </div>
        <p>
          Folio Launcher is a general-audience utility application and does not knowingly collect personal information from children under the age of 13 (or the applicable age of digital consent in your jurisdiction).
        </p>
      </section>

      <section class="card" id="rights">
        <div class="section-header">
          <span class="section-num">05</span>
          <h2>Your Privacy Rights</h2>
        </div>
        <p>
          Depending on your jurisdiction (including under UK GDPR, EU GDPR, and similar regional privacy laws), you have rights regarding transparency, access, and deletion of your personal data. Because Echivalry does not collect, store, or process your personal data on external servers, you maintain direct control over your information on your device at all times.
        </p>
      </section>

      <section class="card" id="changes">
        <div class="section-header">
          <span class="section-num">06</span>
          <h2>Changes to This Privacy Policy</h2>
        </div>
        <p>
          We may update this Privacy Policy from time to time to reflect app updates or regulatory changes. Any updates will be posted on this page with a revised effective date.
        </p>
      </section>

      <section class="card" id="contact">
        <div class="section-header">
          <span class="section-num">07</span>
          <h2>Contact Us</h2>
        </div>
        <p>
          If you have any questions about this Privacy Policy or Folio Launcher&rsquo;s privacy practices, please reach out directly:
        </p>
        <div class="contact-box">
          <div class="contact-meta">
            <span class="contact-label">Developer</span>
            <span class="contact-value">Echivalry</span>
          </div>
          <!-- Replace support@echivalry.com with your public support email before uploading -->
          <a class="email-btn" href="mailto:dev.echivalry@gmail.com">dev.echivalry@gmail.com</a>
        </div>
      </section>
    </main>

    <footer>
      <span>&copy; 2026 Echivalry. All rights reserved.</span>
      <span>Folio Launcher for Android</span>
    </footer>
  </div>
</body>
</html>
