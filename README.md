# Project Responsive Web Design using Bootstrap
## Date: 02/12/2026
## Reg.No: 26005061

## AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.


## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Insert the necessary CSS and JavaScript files as external in order to use Bootstrap.

### Step 5:
Create a HTML file and include the needed Bootstrap components.

### Step 6:
Publish the website in the LocalHost.

## PROGRAM :
~~~
index.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dribbble Clone - Santosh Kumaran S</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

  <!-- Navbar: collapses into a hamburger below the lg breakpoint -->
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark sticky-top">
    <div class="container-fluid px-3 px-lg-4">
      <a class="navbar-brand fs-3 fw-bold fst-italic" href="#">dribbble</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mainNav" aria-controls="mainNav" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="mainNav">
        <ul class="navbar-nav me-auto mb-2 mb-lg-0">
          <li class="nav-item"><a class="nav-link active" href="#shots">Shots</a></li>
          <li class="nav-item"><a class="nav-link" href="#designers">Designers</a></li>
          <li class="nav-item"><a class="nav-link" href="#teams">Teams</a></li>
          <li class="nav-item"><a class="nav-link" href="#community">Community</a></li>
          <li class="nav-item"><a class="nav-link" href="#jobs">Jobs</a></li>
        </ul>
        <form class="d-flex flex-column flex-lg-row align-items-lg-center gap-2 gap-lg-3 pb-3 pb-lg-0" role="search">
          <a class="nav-link text-light-emphasis" href="#">Sign up</a>
          <a class="nav-link text-light-emphasis" href="#">Sign in</a>
          <input class="form-control form-control-sm" type="search" placeholder="Search" aria-label="Search">
        </form>
      </div>
    </div>
  </nav>

  <!-- Hero: text and buttons stack on phones -->
  <header class="bg-dark bg-opacity-75 text-white text-center py-4 py-md-5">
    <div class="container px-4">
      <p class="fs-6 fs-md-5 mb-3">
        <strong class="d-block d-sm-inline">What are you working on?</strong>
        <span class="text-white-50">Dribbble is show and tell for designers.</span>
      </p>
      <div class="d-grid d-sm-flex gap-2 justify-content-sm-center col-10 col-sm-12 mx-auto">
        <a href="#" class="btn btn-secondary">Learn more</a>
        <a href="#" class="btn btn-danger">Sign up</a>
      </div>
    </div>
  </header>

  <!-- Filter bar: wraps on narrow screens -->
  <section class="bg-white border-bottom py-2" id="shots">
    <div class="container d-flex flex-wrap justify-content-center align-items-center gap-1 gap-sm-3">
      <div class="dropdown">
        <button class="btn btn-link text-dark text-decoration-none dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false">Popular</button>
        <ul class="dropdown-menu">
          <li><a class="dropdown-item" href="#">Popular</a></li>
          <li><a class="dropdown-item" href="#">New &amp; Noteworthy</a></li>
          <li><a class="dropdown-item" href="#">Following</a></li>
        </ul>
      </div>
      <div class="dropdown">
        <button class="btn btn-link text-dark text-decoration-none dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false">Shots</button>
        <ul class="dropdown-menu">
          <li><a class="dropdown-item" href="#">Shots</a></li>
          <li><a class="dropdown-item" href="#">Animated GIFs</a></li>
          <li><a class="dropdown-item" href="#">Attachments</a></li>
        </ul>
      </div>
      <div class="dropdown">
        <button class="btn btn-link text-dark text-decoration-none dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false">Now</button>
        <ul class="dropdown-menu">
          <li><a class="dropdown-item" href="#">Now</a></li>
          <li><a class="dropdown-item" href="#">This Past Week</a></li>
          <li><a class="dropdown-item" href="#">This Past Month</a></li>
          <li><a class="dropdown-item" href="#">All Time</a></li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Shots grid: 1 col phone, 2 col sm, 3 col lg, 4 col xl, 6 col xxl -->
  <main class="container-fluid px-3 px-lg-4 py-4 py-md-5">
    <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 row-cols-xxl-6 g-3 g-md-4">

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/famous/400/300" class="card-img-top object-fit-cover" alt="Famous shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span>&#128279;</span><span>&#128065; 4,044 &nbsp;&#128172; 14 &nbsp;&#9829; 290</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">Famous</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/balkan/400/300" class="card-img-top object-fit-cover" alt="Balkan Brothers shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span class="badge text-bg-success">Team</span><span>&#128065; 2,404 &nbsp;&#128172; 13 &nbsp;&#9829; 236</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">Balkan Brothers</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/losert/400/300" class="card-img-top object-fit-cover" alt="Jan Losert shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span>&#128279;</span><span>&#128065; 3,985 &nbsp;&#128172; 17 &nbsp;&#9829; 264</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">Jan Losert</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/mattias/400/300" class="card-img-top object-fit-cover" alt="Mattias Johansson shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span>&#128279;</span><span>&#128065; 2,602 &nbsp;&#128172; 23 &nbsp;&#9829; 186</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">Mattias Johansson</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/closer/400/300" class="card-img-top object-fit-cover" alt="Ruslan Siiz shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span>&#128279;</span><span>&#128065; 2,369 &nbsp;&#128172; 8 &nbsp;&#9829; 178</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">Ruslan Siiz</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/paperpillar/400/300" class="card-img-top object-fit-cover" alt="Paperpillar shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span>&#128279;</span><span>&#128065; 2,025 &nbsp;&#128172; 6 &nbsp;&#9829; 160</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">Paperpillar</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/alfrey/400/300" class="card-img-top object-fit-cover" alt="Alfrey Davilla shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span class="badge text-bg-dark">GIF</span><span>&#128065; 1,841 &nbsp;&#128172; 6 &nbsp;&#9829; 158</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">Alfrey Davilla</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/studiojq/400/300" class="card-img-top object-fit-cover" alt="Studio-JQ shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span class="badge text-bg-success">Team</span><span>&#128065; 2,179 &nbsp;&#128172; 4 &nbsp;&#9829; 158</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">Studio-JQ</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/romain/400/300" class="card-img-top object-fit-cover" alt="RomainTrystram shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span>&#128279;</span><span>&#128065; 1,872 &nbsp;&#128172; 8 &nbsp;&#9829; 148</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">RomainTrystram</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/infull/400/300" class="card-img-top object-fit-cover" alt="inFullMobile shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span>&#128279;</span><span>&#128065; 2,167 &nbsp;&#128172; 9 &nbsp;&#9829; 134</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">inFullMobile</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/fourplus/400/300" class="card-img-top object-fit-cover" alt="FourPlus Studio shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span>&#128279;</span><span>&#128065; 1,371 &nbsp;&#128172; 9 &nbsp;&#9829; 127</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">FourPlus Studio</a></div>
      </div></div>

      <div class="col"><div class="card h-100 border-0 shadow-sm">
        <div class="ratio ratio-4x3"><img src="https://picsum.photos/seed/muti/400/300" class="card-img-top object-fit-cover" alt="MUTI shot"></div>
        <div class="card-body d-flex flex-wrap justify-content-between align-items-center gap-1 text-secondary small py-2">
          <span>&#128279;</span><span>&#128065; 728 &nbsp;&#128172; 3 &nbsp;&#9829; 118</span></div>
        <div class="card-footer bg-white border-0 pt-0 pb-3"><a href="#" class="text-decoration-none fw-semibold">MUTI</a></div>
      </div></div>

    </div>

    <div class="d-grid d-sm-flex justify-content-sm-center mt-4 mt-md-5">
      <a href="#" class="btn btn-outline-danger btn-lg">Load more shots</a>
    </div>
  </main>

  <!-- Benefits: stacked on phones, 3 columns from md up -->
  <section class="bg-white border-top py-4 py-md-5" id="community">
    <div class="container">
      <div class="row text-center g-3 g-md-4">
        <div class="col-12 col-md-4">
          <h2 class="h5">Get discovered</h2>
          <p class="text-secondary mb-0">Share your work with a community of designers and get feedback.</p>
        </div>
        <div class="col-12 col-md-4">
          <h2 class="h5">Find inspiration</h2>
          <p class="text-secondary mb-0">Browse popular shots from designers all over the world.</p>
        </div>
        <div class="col-12 col-md-4">
          <h2 class="h5">Get hired</h2>
          <p class="text-secondary mb-0">Connect with teams who are looking for design talent.</p>
        </div>
      </div>
      <div class="d-grid d-sm-flex justify-content-sm-center mt-4">
        <a href="#" class="btn btn-danger btn-lg">Sign up for free</a>
      </div>
    </div>
  </section>

  <!-- Footer: stacked and centered on phones, 3 columns from md up -->
  <footer class="bg-dark text-white-50 py-4">
    <div class="container">
      <div class="row align-items-center gy-3 text-center">
        <div class="col-12 col-md-4 text-md-start">
          <span class="fs-4 fw-bold fst-italic text-white">dribbble</span>
        </div>
        <div class="col-12 col-md-4">
          <a href="#" class="text-white-50 text-decoration-none mx-2">About</a>
          <a href="#" class="text-white-50 text-decoration-none mx-2">Terms</a>
          <a href="#" class="text-white-50 text-decoration-none mx-2">Privacy</a>
        </div>
        <div class="col-12 col-md-4 text-md-end">
          Designed by <strong class="text-white">Santosh Kumaran S</strong>
        </div>
      </div>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

~~~


## OUTPUT:
![alt text](<Screenshot 2026-12-02 203558.png>)

![alt text](<Screenshot 2026-12-02 203611.png>)
## RESULT:
The Project for responsive web design using Bootstrap is completed successfully.
