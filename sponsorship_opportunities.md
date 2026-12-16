---
layout: page
title: Sponsorship Opportunities
---

<!--
  APBJC 2027 sponsorship packages: responsive embed
  Desktop (wide screen, mouse): the PDF is embedded in the page.
  Phones and tablets: text version of the packages plus a PDF download button.

  HOW TO USE
  1. Upload APBJC_2027_Sponsorship_Exhibition_Prospectus.pdf to your site's media/files area.
  2. Replace PDF_URL_HERE (3 places below) with the file's full URL or path.
  3. Paste this whole snippet into a "Custom HTML" / "Embed code" block on the sponsorship packages page.
-->

<style>
  .apbjc-sp { --navy:#0e2a52; --blue:#1b69aa; --teal:#2e9a93; --red:#d72131; --ink:#3f3a3a; --muted:#5b6472; --line:#d9e2ec; --pale:#f2f6fa;
    font-family: inherit; color: var(--ink); line-height: 1.55; max-width: 960px; margin: 0 auto; }
  .apbjc-sp *, .apbjc-sp *::before, .apbjc-sp *::after { box-sizing: border-box; }

  /* ---------- show/hide logic ---------- */
  .apbjc-sp__desktop { display: none; }
  .apbjc-sp__mobile  { display: block; }
  @media (min-width: 992px) and (hover: hover) and (pointer: fine) {
    .apbjc-sp__desktop { display: block; }
    .apbjc-sp__mobile  { display: none; }
  }

  /* ---------- desktop embed ---------- */
  .apbjc-sp__frame { width: 100%; height: 900px; border: 1px solid var(--line); border-radius: 8px; background: var(--pale); }
  .apbjc-sp__frame-note { margin: 12px 0 0; font-size: 0.95rem; color: var(--muted); }

  /* ---------- shared ---------- */
  .apbjc-sp a { color: var(--blue); }
  .apbjc-sp a:focus-visible, .apbjc-sp summary:focus-visible { outline: 3px solid var(--blue); outline-offset: 2px; border-radius: 4px; }
  .apbjc-sp__btn { display: inline-block; padding: 0.8em 1.4em; border-radius: 999px; font-weight: 700; text-decoration: none; text-align: center; line-height: 1.2; }
  .apbjc-sp a.apbjc-sp__btn--primary { background: var(--navy); color: #fff; }
  .apbjc-sp a.apbjc-sp__btn--accent  { background: var(--red);  color: #fff; }
  .apbjc-sp a.apbjc-sp__btn--ghost   { background: #fff; color: var(--navy); border: 2px solid var(--navy); }

  /* ---------- mobile content ---------- */
  .apbjc-sp__mobile h2 { margin: 0 0 4px; color: var(--navy); font-size: 1.6rem; line-height: 1.2; }
  .apbjc-sp__mobile h3 { margin: 32px 0 10px; color: var(--navy); font-size: 1.2rem; line-height: 1.25; }
  .apbjc-sp__meta { margin: 0 0 16px; color: var(--muted); }
  .apbjc-sp__actions { display: flex; flex-direction: column; gap: 10px; margin: 16px 0 8px; }
  .apbjc-sp__tier { border: 1px solid var(--line); border-radius: 10px; margin: 0 0 10px; background: #fff; }
  .apbjc-sp__tier summary { display: flex; align-items: center; gap: 10px; padding: 14px 16px; cursor: pointer; list-style: none; min-height: 48px; }
  .apbjc-sp__tier summary::-webkit-details-marker { display: none; }
  .apbjc-sp__tier summary::after { content: "+"; margin-left: 10px; font-size: 1.4rem; color: var(--muted); line-height: 1; }
  .apbjc-sp__tier[open] summary::after { content: "\2212"; }
  .apbjc-sp__dot { width: 12px; height: 12px; border-radius: 50%; flex: none; background: var(--c); }
  .apbjc-sp__name { font-weight: 700; color: var(--navy); font-size: 1.05rem; }
  .apbjc-sp__price { margin-left: auto; font-weight: 700; color: var(--red); font-size: 1.1rem; white-space: nowrap; }
  .apbjc-sp__tier ul { margin: 0; padding: 0 16px 14px 36px; }
  .apbjc-sp__tier li { margin: 0 0 6px; }
  .apbjc-sp__fn { margin: 0; padding: 0 16px 14px; font-size: 0.9rem; color: var(--muted); font-style: italic; }
  .apbjc-sp__opts { margin: 0; padding: 0; list-style: none; border-top: 1px solid var(--line); }
  .apbjc-sp__opts li { display: flex; justify-content: space-between; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--line); }
  .apbjc-sp__opts small { display: block; color: var(--muted); font-size: 0.88rem; }
  .apbjc-sp__opts strong { color: var(--red); white-space: nowrap; }
  .apbjc-sp__usd { margin: 10px 0 0; font-size: 0.9rem; color: var(--muted); font-style: italic; }
  .apbjc-sp__contact { margin-top: 32px; padding: 20px; border-radius: 12px; background: var(--navy); color: #fff; }
  .apbjc-sp__contact h3 { margin: 0 0 8px; color: #fff; }
  .apbjc-sp__contact p { margin: 0 0 4px; }
  .apbjc-sp__contact a:not(.apbjc-sp__btn) { color: #9adbd5; }
  .apbjc-sp__contact .apbjc-sp__btn { margin-top: 14px; display: block; }
</style>

<section class="apbjc-sp" id="apbjc-sponsorship" aria-label="APBJC 2027 sponsorship and exhibition packages">

  <!-- ============ DESKTOP: embedded PDF (inserted by the script below) ============ -->
  <div class="apbjc-sp__desktop" id="apbjc-sp-desktop">
    <p class="apbjc-sp__frame-note">
      Prefer to read it offline?
      <a data-pdf href="/files/Sponsorship_Prospectus.pdf" download>Download the prospectus (PDF)</a>.
    </p>
  </div>

  <!-- ============ PHONES AND TABLETS: text version + download ============ -->
  <div class="apbjc-sp__mobile">
    <h2>Sponsor APBJC 2027</h2>
    <p class="apbjc-sp__meta">2nd Asia &amp; Pacific Bioinformatics Joint Congress<br>SUNTEC Singapore, 28 September – 1 October 2027</p>

    <div class="apbjc-sp__actions">
      <a class="apbjc-sp__btn apbjc-sp__btn--primary" data-pdf href="files/Sponsorship_Prospectus.pdf" download>Download the full prospectus (PDF)</a>
      <a class="apbjc-sp__btn apbjc-sp__btn--accent" href="https://meetings.hubspot.com/melissa-badami?uuid=b08eb656-b695-4fa0-97fc-e3a0756567cc">Book a meeting with Melissa</a>
    </div>

    <h3>Sponsorship packages</h3>

    <details class="apbjc-sp__tier" style="--c:#46566e">
      <summary><span class="apbjc-sp__dot"></span><span class="apbjc-sp__name">Platinum</span><span class="apbjc-sp__price">$8,500</span></summary>
      <ul>
        <li>Either sponsored 15 minute Tech Talk or Lunch &amp; Learn*</li>
        <li>Two exhibit spaces or an additional Tech Talk</li>
        <li>Logo displayed on screens between sessions</li>
        <li>Logo on the congress website &amp; program booklet</li>
        <li>Three complimentary registrations</li>
        <li>Three invitations to the VIP dinner</li>
      </ul>
      <p class="apbjc-sp__fn">*Includes 100 lunch tickets for sponsors to distribute</p>
    </details>

    <details class="apbjc-sp__tier" style="--c:#c28f1f">
      <summary><span class="apbjc-sp__dot"></span><span class="apbjc-sp__name">Gold</span><span class="apbjc-sp__price">$6,500</span></summary>
      <ul>
        <li>Either sponsored 15 minute Tech Talk or Lunch &amp; Learn*</li>
        <li>One exhibition space</li>
        <li>Logo displayed on screens between sessions</li>
        <li>Logo on the congress website &amp; program booklet</li>
        <li>Two complimentary registrations</li>
        <li>Two invitations to the VIP dinner</li>
      </ul>
      <p class="apbjc-sp__fn">*Includes 100 lunch tickets for sponsors to distribute</p>
    </details>

    <details class="apbjc-sp__tier" style="--c:#7f8c9a">
      <summary><span class="apbjc-sp__dot"></span><span class="apbjc-sp__name">Silver</span><span class="apbjc-sp__price">$3,500</span></summary>
      <ul>
        <li>Sponsored 15 minute Tech Talk</li>
        <li>One exhibition space</li>
        <li>Logo displayed on screens between sessions</li>
        <li>Logo on the congress website &amp; program booklet</li>
        <li>One complimentary registration</li>
      </ul>
    </details>

    <details class="apbjc-sp__tier" style="--c:#a9653a">
      <summary><span class="apbjc-sp__dot"></span><span class="apbjc-sp__name">Bronze</span><span class="apbjc-sp__price">$2,500</span></summary>
      <ul>
        <li>One exhibition space</li>
        <li>Logo displayed on screens between sessions</li>
        <li>Logo on the congress website &amp; program booklet</li>
        <li>One complimentary registration</li>
      </ul>
    </details>

    <details class="apbjc-sp__tier" style="--c:#2e9a93">
      <summary><span class="apbjc-sp__dot"></span><span class="apbjc-sp__name">Academic</span><span class="apbjc-sp__price">$1,800</span></summary>
      <ul>
        <li>One exhibition space</li>
        <li>Logo displayed on screens between sessions</li>
        <li>Logo on the congress website &amp; program booklet</li>
        <li>One complimentary registration</li>
      </ul>
    </details>

    <h3>Additional sponsorship options</h3>
    <ul class="apbjc-sp__opts">
      <li><span>Lanyards</span><strong>$3,000</strong></li>
      <li><span>Badges</span><strong>$2,000</strong></li>
      <li><span>Lunch &amp; Learn sponsor<small>Includes 100 lunch tickets</small></span><strong>$3,000</strong></li>
      <li><span>Coffee break</span><strong>$2,000</strong></li>
      <li><span>Success Circle</span><strong>$500</strong></li>
    </ul>
    <p class="apbjc-sp__usd">All prices are in USD.</p>

    <div class="apbjc-sp__contact">
      <h3>Secure your sponsorship today</h3>
      <p><strong>Melissa Badami</strong></p>
      <p>Senior Sponsorship Sales Manager</p>
      <p><a href="mailto:mbadami@showcare.com">mbadami@showcare.com</a></p>
      <a class="apbjc-sp__btn apbjc-sp__btn--accent" href="https://meetings.hubspot.com/melissa-badami?uuid=b08eb656-b695-4fa0-97fc-e3a0756567cc">Book a meeting with Melissa</a>
      <a class="apbjc-sp__btn apbjc-sp__btn--ghost" style="background:transparent;color:#fff;border-color:#fff" data-pdf href="files/Sponsorship_Prospectus.pdf" download>Download the full prospectus (PDF)</a>
    </div>
  </div>
</section>

<script>
  /* Loads the PDF viewer only on wide screens with a mouse, so phones and tablets never download it. */
  (function () {
    var root = document.getElementById('apbjc-sponsorship');
    if (!root || !window.matchMedia) return;
    var holder = root.querySelector('#apbjc-sp-desktop');
    var pdf = root.querySelector('a[data-pdf]').getAttribute('href');
    var mq = window.matchMedia('(min-width: 992px) and (hover: hover) and (pointer: fine)');
    var loaded = false;
    function load() {
      if (loaded || !mq.matches) return;
      loaded = true;
      var obj = document.createElement('object');
      obj.className = 'apbjc-sp__frame';
      obj.type = 'application/pdf';
      obj.data = pdf + '#view=FitH&navpanes=0';
      obj.setAttribute('aria-label', 'APBJC 2027 sponsorship and exhibition prospectus (PDF)');
      obj.innerHTML = '<p style="padding:16px">Your browser can\u2019t display the PDF here. ' +
        '<a href="' + pdf + '">Open or download the prospectus</a>.</p>';
      holder.insertBefore(obj, holder.firstChild);
    }
    load();
    if (mq.addEventListener) mq.addEventListener('change', load); else if (mq.addListener) mq.addListener(load);
  })();
</script>

<!--
#### We welcome the participation of institutes and companies as sponsors of APBJC 2027.

APBJC info here.

## Option 1

- Complimentary conference registrations

## Option 2


## Other

Other forms of sponsorships (e.g., sponsoring coffee breaks, etc. are also welcomed) please contact the Sponsorships Chair [{{ site.team.industry_chair }}](mailto:{{ site.team.industry_chair_email }}).	

-->
