# bmis235-finalproject
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SmallWins: Daily progress for IEPs</title>
<meta name="description" content="An AI tool that helps teachers capture small daily wins and turn them into individualized IEP goals and progress reports.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700&family=Nunito+Sans:wght@400;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #f6f9fa;
    --ink: #1d2b3a;
    --muted: #4f6272;
    --teal: #1f7a78;
    --sun: #f4b942;
    --tint: #e2eeee;
    --line: #cddcdc;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #12202b;
      --ink: #eaf1f3;
      --muted: #a9bcc6;
      --teal: #6fd0cb;
      --sun: #f4b942;
      --tint: #1b3140;
      --line: #2c4556;
    }
  }
  * { box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--ink);
    font-family: "Nunito Sans", system-ui, sans-serif;
    font-size: 1.0625rem;
    line-height: 1.65;
  }
  .wrap { max-width: 960px; margin: 0 auto; padding: 0 1.5rem; }
  h1, h2, h3 {
    font-family: "Bricolage Grotesque", "Nunito Sans", system-ui, sans-serif;
    line-height: 1.15;
    margin: 0;
  }
  header { padding: 1.5rem 0; }
  header .wrap { display: flex; justify-content: space-between; align-items: center; }
  .brand { font-family: "Bricolage Grotesque", sans-serif; font-weight: 700; font-size: 1.25rem; }
  nav a { color: var(--muted); text-decoration: none; margin-left: 1.5rem; }
  nav a:hover, nav a:focus-visible { color: var(--teal); text-decoration: underline; }

  .hero { padding: 3rem 0 4rem; display: grid; gap: 3rem; grid-template-columns: 1.1fr 1fr; align-items: center; }
  .hero h1 { font-size: clamp(2.25rem, 5vw, 3.5rem); font-weight: 700; letter-spacing: -0.02em; }
  .hero p { color: var(--muted); max-width: 34rem; margin: 1.25rem 0 2rem; }
  .btn {
    display: inline-block; background: var(--teal); color: #fff; text-decoration: none;
    padding: .8rem 1.4rem; border-radius: 999px; font-weight: 600;
  }
  @media (prefers-color-scheme: dark) { .btn { color: #0d1a22; } }
  .btn:hover { filter: brightness(1.08); }
  :focus-visible { outline: 3px solid var(--sun); outline-offset: 3px; }

  .log { background: var(--tint); border: 1px solid var(--line); border-radius: 16px; padding: 1.5rem; }
  .log h2 { font-size: 1rem; color: var(--muted); font-weight: 500; margin-bottom: 1rem; }
  .log ul { list-style: none; margin: 0; padding: 0; display: grid; gap: .75rem; }
  .log li {
    display: flex; gap: .75rem; align-items: flex-start;
    background: var(--bg); border-radius: 10px; padding: .75rem 1rem;
  }
  .log li::before {
    content: ""; flex: none; width: 1.1rem; height: 1.1rem; margin-top: .3rem;
    border-radius: 50%; background: var(--sun);
  }

  section { padding: 3.5rem 0; border-top: 1px solid var(--line); }
  section h2 { font-size: 1.75rem; margin-bottom: 1rem; }
  .lead { color: var(--muted); max-width: 40rem; }
  .steps { display: grid; gap: 1.5rem; grid-template-columns: repeat(3, 1fr); margin-top: 2rem; padding: 0; list-style: none; counter-reset: s; }
  .steps li { counter-increment: s; }
  .steps li::before {
    content: counter(s); display: grid; place-items: center; width: 2rem; height: 2rem;
    border-radius: 50%; background: var(--teal); color: var(--bg); font-weight: 700; margin-bottom: .75rem;
  }
  .steps h3 { font-size: 1.15rem; margin-bottom: .35rem; }
  .steps p { margin: 0; color: var(--muted); }

  footer { border-top: 1px solid var(--line); padding: 2rem 0; color: var(--muted); font-size: .95rem; }

  @media (max-width: 720px) {
    .hero, .steps { grid-template-columns: 1fr; }
    nav a:first-child { margin-left: 0; }
  }
  @media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } }
</style>
</head>
<body>
  <header>
    <div class="wrap">
      <span class="brand">SmallWins</span>
      <nav>
        <a href="#problem">The problem</a>
        <a href="#how">How it works</a>
      </nav>
    </div>
  </header>

  <main>
    <div class="wrap hero">
      <div>
        <h1>Every small win belongs in the IEP.</h1>
        <p>Preschool-aged autistic children make progress every day. SmallWins helps teachers capture it in seconds, then turns those observations into individualized, measurable IEP goals.</p>
        <a class="btn" href="#how">See how it works</a>
      </div>
      <aside class="log" aria-label="Example of logged wins">
        <h2>Today's wins</h2>
        <ul>
          <li>Unwrapped a snack without help</li>
          <li>Said "Ms. Rivera" at arrival</li>
          <li>Moved to circle time without distress</li>
        </ul>
      </aside>
    </div>

    <section id="problem">
      <div class="wrap">
        <h2>The problem</h2>
        <p class="lead">IEP goals tend to focus on big milestones, like spelling a name or writing numbers. For a young autistic child, real progress often looks smaller: opening a snack, saying a teacher's name, getting through a transition. These wins are real data, but they are hard to capture and rarely make it into the formal record. The paperwork ends up telling a different story than the classroom.</p>
      </div>
    </section>

    <section id="how">
      <div class="wrap">
        <h2>How it works</h2>
        <ol class="steps">
          <li>
            <h3>Log in seconds</h3>
            <p>Teachers record a win by voice, tap, or short note during the day.</p>
          </li>
          <li>
            <h3>See the pattern</h3>
            <p>Wins are grouped by skill area, so small steps add up to visible progress.</p>
          </li>
          <li>
            <h3>Draft the IEP</h3>
            <p>AI suggests individualized goals and progress reports. The teacher and IEP team review and approve everything.</p>
          </li>
        </ol>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap">Created by Your Name</div>
  </footer>
</body>
</html>
