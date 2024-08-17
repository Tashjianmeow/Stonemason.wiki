<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>STONEMASON</title>
  <style>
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
  </style>
</head>

<body>
  <header>
    <h1>STONEMASON</h1>
    <nav>
      <ul>
        <li><a href="#" onclick="loadPage('home')">Home</a></li>
        <li><a href="#" onclick="loadPage('about')">About</a></li>
        <li><a href="#" onclick="loadPage('authors')">Authors</a></li>
        <li><a href="#" onclick="loadPage('articles')">Articles</a></li>
        <li><a href="#search"><img src="search-icon.png" alt="Search" class="search-icon"></a></li>
      </ul>
    </nav>
  </header>

  <div class="main-content">
    <div class="container" id="main-container">
      <!-- Main content will be loaded here dynamically -->
    </div>

    <!-- Sidebar -->
    <aside class="sidebar">
      <h3>Latest Articles</h3>
      <ul id="article-list">
        <!-- Article list will be populated dynamically -->
      </ul>
      <div class="button-group">
        <button onclick="navigateToPrevious()">Previous</button>
        <button onclick="navigateToNext()">Next</button>
      </div>
    </aside>
  </div>

  <script>
    const articles = [
      {
        id: 1,
        title: "Militarism and the Normalization of Violence",
        category: "Political",
        author: "Edward Tashjian",
        date: "August 17, 2024",
        content: "The alarming ways in which violence and militarism pervade civilian places are brought to light by Nancy Scheper-Hughes and Catherine Lutz...",
        fullContent: "The alarming ways in which violence and militarism pervade civilian places are brought to light by Nancy Scheper-Hughes and Catherine Lutz. Bodies, Death and Silence written by Scheper-Hughes sheds light on the atrocities that the Brazilian state perpetrated against its own, and poor, citizens during the 20th century. Within the context of Homefront, Lutz's introduction investigates how the military's presence industrializes and militarizes places such as Fayetteville. Despite their focusing on distinct scenarios, both authors demonstrate and discuss how normalizing violence has devastating effects on civilian populations.  A chilling aspect of Scheper-Hughes' ethnography is her analysis of the bureaucratic, institutional processes that enabled the Brazilian state's violence against the poor and expendable sectors of society. She argues that the wealthy elite pathologized the hunger, deprivation and desperation of the favela residents as signs of an inherent dangerousness that threatened political stability. This framing then justified using counterinsurgency tactics like torture, disappearances and massacres in the name of security. The mundane paperwork and bureaucracy around monitoring, detaining and disappearing undesirables reveals how such atrocities became routine exercises of state power. Similarly, Lutz explores how the omnipresent nature of the military in places like Fayetteville reshapes civilian life around narratives of militarism and warfare. While acknowledging some economic benefits, she argues persuasively that the militarization of urban and community spaces has pervasive effects. The mixing of military and civilian spheres - in schools, businesses, entertainment and more - makes violence, hyper-masculinity, and hierarchical power structures feel normalized. Like the bureaucratic processes in Brazil, this everyday militarization risks making war and violence a constant, expected part of life, eroding genuine peace and stability. Scheper-Hughes' and Lutz's analyses intersect in the shared concern that the normalization of violence dehumanizes individuals, reduces them to instruments or impediments to state or military objectives, and perpetuates a cycle of suffering. The books thus call for critical examination of how state and military practices penetrate and reshape civilian spaces, and urge for conscious resistance against normalizing violence."
      },
      {
        id: 2,
        title: "The Psychological Effects of War on Soldiers",
        category: "Psychological",
        author: "John Doe",
        date: "August 16, 2024",
        content: "War has long-lasting psychological effects on soldiers, often leading to conditions such as PTSD and depression...",
        fullContent: "War has long-lasting psychological effects on soldiers, often leading to conditions such as PTSD and depression. The trauma experienced during combat can alter mental health, causing issues like flashbacks, nightmares, and severe anxiety. The psychological impact of war is not confined to the battlefield; it extends into the soldiers' personal lives and relationships, often resulting in difficulties in reintegration into civilian life. Comprehensive mental health support and understanding are essential for addressing these issues and assisting soldiers in their recovery and adjustment to post-war life."
      }
    ];

    function loadPage(page) {
      let content = '';
      if (page === 'home') {
        content = '<h2>Welcome to STONEMASON</h2><p>Your go-to place for insightful articles and research.</p>';
      } else if (page === 'about') {
        content = '<h2>About Us</h2><p>STONEMASON is dedicated to providing quality research and articles on various topics.</p>';
      } else if (page === 'authors') {
        content = '<h2>Meet Our Authors</h2><p>Learn more about the people behind the research and articles.</p>';
      } else if (page === 'articles') {
        content = '<h2>Articles</h2>';
        articles.forEach(article => {
          content += `<div class="article">
            <h2>${article.title}</h2>
            <p class="publish-date">${article.date} | Category: ${article.category} | Author: ${article.author}</p>
            <p>${article.content} <a href="#" onclick="showFullContent(${article.id})">Read more</a></p>
          </div>`;
        });
      }
      document.getElementById('main-container').innerHTML = content;
    }

    function showFullContent(id) {
      const article = articles.find(article => article.id === id);
      if (article) {
        document.getElementById('main-container').innerHTML = `<h2>${article.title}</h2>
          <p class="publish-date">${article.date} | Category: ${article.category} | Author: ${article.author}</p>
          <p>${article.fullContent}</p>`;
      }
    }

    function navigateToPrevious() {
      console.log("Previous button clicked");
      // Implement functionality to navigate to the previous set of articles or pages
    }

    function navigateToNext() {
      console.log("Next button clicked");
      // Implement functionality to navigate to the next set of articles or pages
    }

    document.addEventListener('DOMContentLoaded', () => {
      loadPage('home'); // Load the home page content initially
    });
  </script>
</body>

</html>
