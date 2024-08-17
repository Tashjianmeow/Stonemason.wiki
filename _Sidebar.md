body {
  font-family: 'Times New Roman', Times, serif;
  margin: 0;
  padding: 0;
  background: linear-gradient(#F3ECE2, #E2D5C4);
  min-height: 100vh;
}

header {
  background: linear-gradient(#6A7B6B, #A5B29D);
  color: #333;
  padding: 30px 0;
  text-align: center;
}

header h1 {
  font-size: 3em;
  margin: 0;
  padding: 20px;
  font-family: 'Georgia', serif;
}

nav ul {
  list-style-type: none;
  padding: 0;
}

nav ul li {
  display: inline;
  margin-right: 20px;
}

nav ul li a {
  text-decoration: none;
  color: #333;
  font-weight: bold;
  transition: color 0.3s ease;
}

nav ul li a:hover {
  color: #fff;
}

.main-content {
  display: flex;
  width: 95%;
  margin: 20px auto;
}

.container {
  width: 70%;
  background-color: #FCEEDD;
  padding: 20px;
  box-shadow: 10px 10px 60px rgba(0, 0, 0, 0.1);
  margin-right: 20px;
}

.sidebar {
  width: 25%;
  background-color: #E2D5C4;
  padding: 20px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

.article {
  margin-bottom: 40px;
}

.article h2 {
  color: #333;
}

.publish-date {
  font-style: italic;
  color: #666;
  margin-bottom: 10px;
}

.author-details {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #ccc;
}

.author-img {
  width: 100px;
  height: auto;
  margin-bottom: 10px;
  display: block;
  border-radius: 50%;
}

.comments-section {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #ccc;
}

.comments-section h3 {
  margin-bottom: 10px;
}

.comment-form {
  margin-top: 10px;
}

.comment-form input[type="text"],
.comment-form input[type="email"],
.comment-form textarea {
  width: 100%;
  padding: 10px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  font-family: inherit;
  font-size: 1em;
}

.comment-form button {
  padding: 10px 20px;
  background-color: #333;
  color: #fff;
  border: none;
  cursor: pointer;
  border-radius: 5px;
  transition: background-color 0.3s ease;
}

.comment-form button:hover {
  background-color: #555;
}

.sidebar h3 {
  margin-top: 0;
}

.sidebar ul {
  list-style-type: none;
  padding: 0;
}

.sidebar ul li {
  margin-bottom: 10px;
}

.sidebar ul li a {
  text-decoration: none;
  color: #333;
  transition: color 0.3s ease;
}

.sidebar ul li a:hover {
  color: #6A7B6B;
}

.button-group {
  margin-top: 20px;
}

.button-group button {
  padding: 10px 20px;
  margin-right: 10px;
  background-color: #333;
  color: #fff;
  border: none;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.button-group button:hover {
  background-color: #555;
}

.featured-articles {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.article-card {
  background-color: #fff;
  padding: 20px;
  border-radius: 5px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: pointer;
}

.article-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

.article-card h3 {
  margin-top: 0;
  color: #333;
}

.read-more {
  display: inline-block;
  margin-top: 10px;
  color: #6A7B6B;
  font-weight: bold;
}

.author-profile {
  text-align: center;
  margin-bottom: 40px;
}

.author-img-large {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  margin-bottom: 10px;
  object-fit: cover;
}