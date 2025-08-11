<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dianne's Landing Page</title>
  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    body {
      background-color: #ffd6e0; /* Light pink background */
      color: black; /* Text color black */
      font-weight: bold;
      font-family: Arial, sans-serif;
    }
    h1, h2 {
      color: #d63384;
    }
    .profile-img {
      width: 150px;
      height: 150px;
      object-fit: cover;
      border-radius: 50%;
      border: 3px solid #fff;
      box-shadow: 0px 0px 10px rgba(0,0,0,0.2);
    }
    .list-group-item, .card-body, table, textarea, input {
      background-color: #ffb6c1 !important; /* Light pink boxes */
      color: black; /* Black text inside boxes */
    }
    .table th, .table td {
      background-color: #ffb6c1 !important; 
    }
    footer {
      background-color: #ffb6c1;
      text-align: center;
      padding: 10px;
      margin-top: 30px;
      font-style: italic;
    }
  </style>
</head>
<body>
<style>
body {
  background-color: #ffe6f0; 
  background-image: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 48px,
    rgba(0, 0, 0, 0.05) 48px,
    rgba(0, 0, 0, 0.05) 49px
  ),
  repeating-linear-gradient(
    90deg,
    transparent,
    transparent 48px,
    rgba(0, 0, 0, 0.05) 48px,
    rgba(0, 0, 0, 0.05) 49px
  );

  
  background-image:
    url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='50' height='50'><text x='0' y='20' font-size='20' fill='%23ffb6c1'>✿</text></svg>");
  background-repeat: repeat;
}
</style>




  <!-- Navbar -->
  <nav class="navbar navbar-expand-lg navbar-light" style="background-color: #ffb6c1;">
    <div class="container">
      <a class="navbar-brand" href="#">My Page</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="#profile">Profile</a></li>
          <li class="nav-item"><a class="nav-link" href="#hobbies">Hobbies</a></li>
          <li class="nav-item"><a class="nav-link" href="#family">Family</a></li>
          <li class="nav-item"><a class="nav-link" href="#favorites">Favorites</a></li>
          <li class="nav-item"><a class="nav-link" href="#sports">Sports</a></li>
          <li class="nav-item"><a class="nav-link" href="#feedback">Feedback</a></li>
        </ul>
      </div>
    </div>
  </nav>

<!-- Profile -->
<section id="profile" class="container text-center mt-4">
  <img src="https://i.imgur.com/g0gmNqK.jpeg" alt="Profile Picture" class="profile-img mb-3" 
       style="border: 5px solid #ffb6c1; border-radius: 50%; width: 200px; height: 200px; object-fit: cover;">
  
  <h1 style="display: inline-block; background-color: rgba(255, 182, 193, 0.8); 
             padding: 8px 16px; border-radius: 10px;">
    Dianne Enerio
  </h1>
  
  <p>Welcome to my fun and pink landing page!</p>
  <p>私の楽しいランディングページへようこそ</p>
  <hr>
</section>

  <!-- Hobbies -->
  <section id="hobbies" class="container mt-4">
    <h2>Hobbies</h2>
    <ul class="list-group">
      <li class="list-group-item">Watching Horror Movies</li>
      <li class="list-group-item">Playing Games</li>
    </ul>
  </section>

  <!-- Family Members -->
  <section id="family" class="container mt-4">
    <h2>Family Members</h2>
    <table class="table table-bordered table-striped">
      <thead>
        <tr>
          <th>Relation</th>
          <th>Name</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>Mother</td><td>Diana</td></tr>
        <tr><td>Sister</td><td>Judith</td></tr>
        <tr><td>Brother</td><td>Denmark</td></tr>
      </tbody>
    </table>
  </section>

  <!-- Favorites -->
  <section id="favorites" class="container mt-4">
    <h2>Favorites</h2>
    <div class="card mb-3">
      <div class="card-body">
        <p>Food: Shawarma</p>
        <p>Shows: Watching Horror / Anime</p>
      </div>
    </div>
  </section>

<!-- Sports -->
<section id="sports" class="container mt-4">
  <h2>Sports</h2>
  <span class="badge" style="background-color: #ffb6c1; color: black; font-size: 1.2rem; padding: 10px 20px;">
    Badminton
  </span>
</section>

  <!-- Feedback Form -->
  <section id="feedback" class="container mt-4">
    <h2>Feedback Form</h2>
    <form>
      <div class="mb-3">
        <label for="name" class="form-label">Your Name</label>
        <input type="text" class="form-control" id="name" placeholder="Enter your name">
      </div>
      <div class="mb-3">
        <label for="email" class="form-label">Your Email</label>
        <input type="email" class="form-control" id="email" placeholder="Enter your email">
      </div>
      <div class="mb-3">
        <label for="message" class="form-label">Message</label>
        <textarea class="form-control" id="message" rows="3" placeholder="Write something nice!"></textarea>
      </div>
      <button type="submit" class="btn" style="background-color: #ff69b4; color: white; border: none;">
  Submit
</button>
    </form>
  </section>

  <!-- Footer -->
  <footer>
    © 2025 | by Dianne Enerio
  </footer>

  <!-- Bootstrap JS -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
