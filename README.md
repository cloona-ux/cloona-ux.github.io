# cloona-ux.github.io
<!doctype html>
<html lang="en" class="scroll-smooth">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Portfolio</title>
    <!-- Tailwind v3 Browser Script -->
    <script src="https://tailwindcss.com"></script>
    <!-- Optional: Custom Colors/Fonts -->
    <script>
      tailwind.config = {
        theme: {
          extend: {
            colors: {
              brand: 'hsla(193, 64%, 76%, 0.44)',
            },
          },
        },
      };
    </script>
  </head>
  <body class="bg-slate-50 text-slate-900 antialiased">
    <!-- Navigation -->
    <nav class="mx-auto flex max-w-4xl items-center justify-between p-6">
      <a href="#" class="text-xl font-bold tracking-tight">Your Name</a>
      <div class="space-x-6 text-sm font-medium text-slate-600">
        <a href="#projects" class="hover:text-brand">Projects</a>
        <a href="#about" class="hover:text-brand">About</a>
        <a href="#contact" class="hover:text-brand">Contact</a>
      </div>
    </nav>

    <!-- Hero Section -->
    <header class="mx-auto max-w-4xl px-6 py-20">
      <h1 class="text-4xl font-extrabold tracking-tight sm:text-5xl">
        Hi, I'm <span class="text-brand">Your Name</span>.
      </h1>
      <p class="mt-4 max-w-xl text-lg text-slate-600">
        A brief, clear sentence about what you build, design, or specialize in.
      </p>
      <div class="mt-8 flex gap-4">
        <a
          href="#projects"
          class="bg-brand rounded-lg px-5 py-3 text-sm font-semibold text-white shadow hover:bg-blue-700"
        >
          View My Work
        </a>
        <a
          href="#contact"
          class="rounded-lg border border-slate-300 bg-white px-5 py-3 text-sm font-semibold text-slate-700 hover:bg-slate-100"
        >
          Get in Touch
        </a>
      </div>
    </header>

    <!-- Projects Section -->
    <section id="projects" class="mx-auto max-w-4xl px-6 py-16">
      <h2 class="text-2xl font-bold">Featured Projects</h2>
      <div class="mt-8 grid gap-6 sm:grid-cols-2">
        <!-- Project Card 1 -->
        <article class="rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
          <h3 class="text-lg font-semibold">Project One</h3>
          <p class="mt-2 text-sm text-slate-600">
            Short description of the problem you solved and the tools you used.
          </p>
          <a href="#" class="text-brand mt-4 inline-block text-sm font-medium hover:underline">
            View Project &rarr;
          </a>
        </article>

        <!-- Project Card 2 -->
        <article class="rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
          <h3 class="text-lg font-semibold">Project Two</h3>
          <p class="mt-2 text-sm text-slate-600">
            Short description of the problem you solved and the tools you used.
          </p>
          <a href="#" class="text-brand mt-4 inline-block text-sm font-medium hover:underline">
            View Project &rarr;
          </a>
        </article>
      </div>
    </section>

    <!-- Footer -->
    <footer id="contact" class="mx-auto max-w-4xl border-t border-slate-200 px-6 py-12 text-center text-sm text-slate-500">
      <p>Built by Your Name &bull; <a href="mailto:you@example.com" class="text-brand hover:underline">you@example.com</a></p>
    </footer>
  </body>
</html>
