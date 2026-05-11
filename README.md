my first VN project

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MyPortfolio - Andi Saputra</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.0/font/bootstrap-icons.css">
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        .hero-section { background-color: #f8f9fa; padding: 100px 0; }
        .profile-img { width: 150px; height: 150px; border-radius: 50%; border: 5px solid #0d6efd; object-fit: cover; }
        .card-img-top { height: 200px; object-fit: cover; border-radius: 10px 10px 0 0; }
        .gallery-header { background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://via.placeholder.com/1200x400'); background-size: cover; color: white; padding: 60px 0; border-radius: 15px; }
        footer { background-color: #343a40; color: white; padding: 20px 0; }
    </style>
</head>
<body>

    <nav class="navbar navbar-expand-lg navbar-light bg-white sticky-top shadow-sm">
        <div class="container">
            <a class="navbar-brand fw-bold text-primary" href="#">MyPortfolio</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
                    <li class="nav-item"><a class="nav-link" href="#profile">Profile</a></li>
                    <li class="nav-item"><a class="nav-link" href="#gallery">Gallery</a></li>
                    <li class="nav-item"><a class="nav-link" href="#schedule">Schedule</a></li>
                    <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <section id="home" class="hero-section text-center">
        <div class="container">
            <img src="https://via.placeholder.com/150" alt="Andi Saputra" class="profile-img mb-4">
            <h1 class="fw-bold">Andi Saputra</h1>
            <p class="text-muted fs-5">Frontend Developer</p>
            <p class="container col-md-6">Saya adalah frontend developer yang fokus pada pengembangan website modern dan responsive. Menguasai HTML, CSS, Bootstrap, JavaScript, serta framework frontend lainnya.</p>
            <div class="mt-4">
                <span class="badge bg-light text-dark p-2 mx-1 shadow-sm"><i class="bi bi-envelope"></i> andi@gmail.com</span>
                <span class="badge bg-light text-dark p-2 mx-1 shadow-sm"><i class="bi bi-telephone"></i> 08123456789</span>
                <span class="badge bg-light text-dark p-2 mx-1 shadow-sm"><i class="bi bi-geo-alt"></i> Yogyakarta</span>
                <span class="badge bg-light text-dark p-2 mx-1 shadow-sm"><i class="bi bi-mortarboard"></i> S1 Informatika</span>
            </div>
        </div>
    </section>

    <section id="gallery" class="py-5">
        <div class="container">
            <div class="gallery-header text-center mb-5">
                <h2 class="fw-bold">Gallery Portfolio</h2>
                <p>Kumpulan hasil project frontend developer menggunakan HTML, CSS, Bootstrap, dan JavaScript.</p>
                <button class="btn btn-primary">Explore Project</button>
            </div>

            <h3 class="mb-4 fw-bold">My Projects</h3>
            <p class="text-muted mb-4">Berikut beberapa project yang pernah saya kerjakan.</p>

            <div class="row g-4">
                <div class="col-md-4">
                    <div class="card h-100 border-0 shadow-sm">
                        <img src="https://via.placeholder.com/400x250" class="card-img-top" alt="UI Dashboard">
                        <div class="card-body">
                            <h5 class="card-title fw-bold">UI Dashboard</h5>
                            <p class="card-text text-muted small">Dashboard admin modern menggunakan Bootstrap 5 dengan fitur responsive layout.</p>
                            <div class="mb-3">
                                <span class="badge bg-info text-dark">Bootstrap</span>
                                <span class="badge bg-secondary">CSS</span>
                                <span class="badge bg-primary">Frontend</span>
                            </div>
                            <div class="d-flex gap-2">
                                <button class="btn btn-outline-primary btn-sm w-100">View</button>
                                <button class="btn btn-dark btn-sm w-100"><i class="bi bi-code-slash"></i> Source</button>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="card h-100 border-0 shadow-sm">
                        <img src="https://via.placeholder.com/400x250" class="card-img-top" alt="Landing Page">
                        <div class="card-body">
                            <h5 class="card-title fw-bold">Landing Page</h5>
                            <p class="card-text text-muted small">Website promosi produk dengan tampilan elegan dan animasi modern.</p>
                            <div class="mb-3">
                                <span class="badge bg-danger">HTML</span>
                                <span class="badge bg-info text-dark">CSS</span>
                                <span class="badge bg-purple" style="background-color: #6f42c1; color: white;">Bootstrap</span>
                            </div>
                            <div class="d-flex gap-2">
                                <button class="btn btn-outline-primary btn-sm w-100">View</button>
                                <button class="btn btn-dark btn-sm w-100"><i class="bi bi-code-slash"></i> Source</button>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="card h-100 border-0 shadow-sm">
                        <img src="https://via.placeholder.com/400x250" class="card-img-top" alt="E-Commerce">
                        <div class="card-body">
                            <h5 class="card-title fw-bold">E-Commerce</h5>
                            <p class="card-text text-muted small">Sistem toko online modern dengan tampilan responsive dan user friendly.</p>
                            <div class="mb-3">
                                <span class="badge bg-warning text-dark">JavaScript</span>
                                <span class="badge bg-success">Responsive</span>
                                <span class="badge bg-dark">UI Design</span>
                            </div>
                            <div class="d-flex gap-2">
                                <button class="btn btn-outline-primary btn-sm w-100">View</button>
                                <button class="btn btn-dark btn-sm w-100"><i class="bi bi-code-slash"></i> Source</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="schedule" class="py-5 bg-light">
        <div class="container">
            <h3 class="fw-bold mb-4">Activity Schedule</h3>
            <div class="table-responsive bg-white p-3 rounded shadow-sm">
                <table class="table table-hover align-middle text-center">
                    <thead class="table-primary">
                        <tr>
                            <th>No</th>
                            <th>Kegiatan</th>
                            <th>Tanggal</th>
                            <th>Status</th>
                            <th>Progress</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>1</td>
                            <td class="text-start">Frontend Project</td>
                            <td>10 Mei 2026</td>
                            <td><span class="badge bg-success">Selesai</span></td>
                            <td>
                                <div class="progress" style="height: 10px;">
                                    <div class="progress-bar bg-success" style="width: 100%"></div>
                                </div>
                                <small>100%</small>
                            </td>
                        </tr>
                        <tr>
                            <td>2</td>
                            <td class="text-start">Meeting Client</td>
                            <td>12 Mei 2026</td>
                            <td><span class="badge bg-warning text-dark">In Progress</span></td>
                            <td>
                                <div class="progress" style="height: 10px;">
                                    <div class="progress-bar bg-warning" style="width: 50%"></div>
                                </div>
                                <small>50%</small>
                            </td>
                        </tr>
                        <tr>
                            <td>3</td>
                            <td class="text-start">Deploy Website</td>
                            <td>15 Mei 2026</td>
                            <td><span class="badge bg-secondary">Pending</span></td>
                            <td>
                                <div class="progress" style="height: 10px;">
                                    <div class="progress-bar bg-secondary" style="width: 30%"></div>
                                </div>
                                <small>30%</small>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </section>

    <section id="contact" class="py-5">
        <div class="container">
            <div class="row justify-content-center">
                <div class="col-md-8">
                    <h3 class="text-center fw-bold mb-4">Contact Me</h3>
                    <form class="p-4 bg-white shadow-sm rounded">
                        <div class="row">
                            <div class="col-md-6 mb-3">
                                <label class="form-label fw-bold">Nama Lengkap</label>
                                <input type="text" class="form-control" placeholder="Masukkan nama">
                            </div>
                            <div class="col-md-6 mb-3">
                                <label class="form-label fw-bold">Email</label>
                                <input type="email" class="form-control" placeholder="Masukkan email">
                            </div>
                        </div>
                        <div class="mb-3">
                            <label class="form-label fw-bold">Subject</label>
                            <input type="text" class="form-control" placeholder="Masukkan subject">
                        </div>
                        <div class="mb-3">
                            <label class="form-label fw-bold">Pesan</label>
                            <textarea class="form-control" rows="5" placeholder="Masukkan pesan"></textarea>
                        </div>
                        <button type="submit" class="btn btn-primary w-100 py-2 fw-bold"><i class="bi bi-send"></i> Kirim Pesan</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <section class="py-5 bg-light">
        <div class="container">
            <h3 class="text-center fw-bold mb-4">Frequently Asked Questions</h3>
            <div class="accordion col-md-8 mx-auto shadow-sm" id="faqAccordion">
                <div class="accordion-item">
                    <h2 class="accordion-header">
                        <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
                            Apa teknologi yang digunakan?
                        </button>
                    </h2>
                    <div id="faq1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
                        <div class="accordion-body">
                            HTML, CSS, Bootstrap, JavaScript.
                        </div>
                    </div>
                </div>
                <div class="accordion-item">
                    <h2 class="accordion-header">
                        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
                            Apakah website responsive?
                        </button>
                    </h2>
                    <div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
                        <div class="accordion-body">
                            Ya, website responsive untuk desktop, tablet, dan mobile.
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer class="text-center">
        <div class="container">
            <p class="mb-1">&copy; 2026 MyPortfolio Frontend Developer. All rights reserved.</p>
            <div class="fs-4">
                <i class="bi bi-linkedin mx-2"></i>
                <i class="bi bi-github mx-2"></i>
                <i class="bi bi-instagram mx-2"></i>
            </div>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
