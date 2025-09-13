<script>
  // Left-side nav (second header)
  let leftNav = [
    { name: "Home", href: "/" },
    { name: "Features", href: "/features" },
    { name: "Solutions", href: "/solutions" },
    { name: "Resources", href: "/resources" },
    { name: "Pricing", href: "/pricing" }
  ];

  // Right-side buttons (top header)
  let rightNav = [
    { name: "Sign In", href: "/signin", type: "secondary" },
    { name: "Free Trial", href: "/trial", type: "primary" },
    { name: "Contact Us", href: "/contact", type: "outline" }
  ];
</script>

<!-- TOP HEADER -->
<header class="top-header">
  <h1 class="logo"><a href="/">Vinn.AI</a></h1>

  <div class="nav-right">
    {#each rightNav as item}
      <a href={item.href} class="btn {item.type}">{item.name}</a>
    {/each}
  </div>
</header>

<!-- SECOND HEADER (parallel, always visible) -->
<header class="second-header">
  <nav>
    <ul class="left-menu">
      {#each leftNav as item}
        <li><a href={item.href}>{item.name}</a></li>
      {/each}
    </ul>
  </nav>
</header>

<!-- PAGE CONTENT -->
<main class="page">
  <slot />
</main>

<style>
  /* --- TOP HEADER --- */
  .top-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.2rem 2rem;
    background: white;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  }

  .logo {
    font-size: 2rem;
    font-weight: 900;
    color: #2563eb; /* BLUE */
  }
  .logo a {
    text-decoration: none;
    color: inherit;
  }

  /* Right-side buttons */
  .nav-right {
    display: flex;
    gap: 1rem;
  }
  .btn {
    padding: 0.5rem 1.2rem;
    border-radius: 10px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.3s ease-in-out;
    font-size: 1rem;
  }
  .btn.primary {
    background: #22c55e; color: white;
  }
  .btn.primary:hover {
    background: #16a34a; transform: scale(1.1);
  }
  .btn.secondary {
    background: #f59e0b; color: white;
  }
  .btn.secondary:hover {
    background: #d97706; transform: scale(1.1);
  }
  .btn.outline {
    border: 2px solid #2563eb;
    color: #2563eb;
    background: transparent;
  }
  .btn.outline:hover {
    background: #2563eb; color: white; transform: scale(1.1);
  }

  /* --- SECOND HEADER --- */
  .second-header {
    background: #f8fafc;
    padding: 1rem 2rem;
    box-shadow: 0 2px 6px rgba(0,0,0,0.08);
  }

  .left-menu {
    display: flex;
    gap: 2rem;
    list-style: none;
    margin: 0;
    padding: 0;
  }
  .left-menu a {
    text-decoration: none;
    color: #1e293b;
    font-weight: 600;
    font-size: 1.2rem;
    transition: all 0.3s ease;
    display: inline-block;
  }
  .left-menu a:hover {
    color: #2563eb;
    transform: scale(1.2);
  }
  .left-menu a:active {
    transform: scale(1.25);
    color: #1d4ed8;
  }

  /* --- PAGE BODY --- */
  .page {
    max-width: 900px;
    margin: 2rem auto;
    padding: 2rem;
    background: #f8fafc;
    border-radius: 14px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.1);
    line-height: 1.6;
  }
</style>






