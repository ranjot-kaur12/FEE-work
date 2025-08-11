# FEE-work
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Travel Blog</title>
  <link rel="icon" href="favicon.ico" type="image/x-icon">
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      background-color: #f3f9ff;
    }
    header, footer {
      background-color: #003f5c;
      color: white;
      padding: 15px;
      text-align: center;
    }
    nav a {
      margin: 0 15px;
      text-decoration: none;
      color: #ffa600;
      font-weight: bold;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 20px 0;
    }
    table, th, td {
      border: 1px solid #aaa;
      padding: 10px;
      text-align: center;
    }
    form {
      background-color: #e0f7fa;
      padding: 15px;
      border-radius: 5px;
      max-width: 500px;
      margin-top: 20px;
    }
    label {
      display: block;
      margin-top: 10px;
    }
    input, select {
      width: 100%;
      padding: 7px;
      margin-top: 5px;
    }
    .form-section {
      margin-top: 15px;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>My Travel Blog</h1>
    <nav>
      <a href="#">Home</a>
      <a href="#">Destinations</a>
      <a href="#">About</a>
      <a href="#">Contact</a>
    </nav>
  </header>

  <!-- Introduction -->
  <section>
    <p>Welcome to my travel blog! Join me as I explore amazing destinations around the world.</p>
    <img src="travel-image.jpg" alt="Travel Image" width="600">
  </section>

  <!-- Top 3 Travel Destinations -->
  <section>
    <h2>Top 3 Travel Destinations</h2>
    <table>
      <tr>
        <th>Country</th>
        <th>Best Time to Visit</th>
        <th>Language</th>
      </tr>
      <tr>
        <td>Japan</td>
        <td>March - May</td>
        <td>Japanese</td>
      </tr>
      <tr>
        <td>Italy</td>
        <td>April - June</td>
        <td>Italian</td>
      </tr>
      <tr>
        <td>Australia</td>
        <td>September - November</td>
        <td>English</td>
      </tr>
    </table>
  </section>

  <!-- Travel Quote -->
  <section>
    <blockquote>
      "The world is a book, and those who do not travel read only one page." – Saint Augustine
    </blockquote>
  </section>

  <!-- Trip Video -->
  <section>
    <h2>My Trip Highlights</h2>
    <video width="600" controls>
      <source src="trip-video.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
  </section>

  <!-- Background Music -->
  <audio autoplay loop muted>
    <source src="background-music.mp3" type="audio/mpeg">
    Your browser does not support the audio element.
  </audio>

  <!-- Travel Form -->
  <section>
    <h2>Plan Your Trip</h2>
    <form>
      <label for="fullname">Full Name:</label>
      <input type="text" id="fullname" name="fullname" required>

      <label for="destination">Destination Interest:</label>
      <select id="destination" name="destination">
        <option value="japan">Japan</option>
        <option value="italy">Italy</option>
        <option value="australia">Australia</option>
      </select>

      <div class="form-section">
        <label>Type of Traveler:</label>
        <input type="radio" id="solo" name="traveler" value="Solo">
        <label for="solo">Solo</label>

        <input type="radio" id="group" name="traveler" value="Group">
        <label for="group">Group</label>

        <input type="radio" id="family" name="traveler" value="Family">
        <label for="family">Family</label>
      </div>

      <label for="email">Email ID:</label>
      <input type="email" id="email" name="email" required>

      <br><br>
      <input type="submit" value="Submit">
    </form>
  </section>

  <!-- Footer -->
  <footer>
    &copy; 2025 My Travel Blog. All rights reserved.
  </footer>

</body>
</html>
