<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>STONEMASON</title>
  <link rel="stylesheet" href="styles.css">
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
        fullContent: "The alarming ways in which violence and militarism pervade civilian places are brought to light by Nancy Scheper-Hughes and Catherine Lutz. Bodies, Death and Silence written by Scheper-Hughes sheds light on the atrocities that the Brazilian state perpetrated against its own, and poor, citizens during the 20th century. Within the context of Homefront, Lutz's introduction investigates how the military's presence industrializes and militarizes places such as Fayetteville. Despite their focusing on distinct scenarios, both authors demonstrate and discuss how normalizing violence has devastating effects on civilian populations.  A chilling aspect of Scheper-Hughes' ethnography is her analysis of the bureaucratic, institutional processes that enabled the Brazilian state's violence against the poor and expendable sectors of society. She argues that the wealthy elite pathologized the hunger, deprivation and desperation of the favela residents as signs of an inherent dangerousness that threatened political stability. This framing then justified using counterinsurgency tactics like torture, disappearances and massacres in the name of security. The mundane paperwork and bureaucracy around monitoring, detaining and disappearing undesirables reveals how such atrocities became routine exercises of state power. Similarly, Lutz explores how the omnipresent nature of the military in places like Fayetteville reshapes civilian life around narratives of militarism and warfare. While acknowledging some economic benefits, she argues persuasively that the militarization of urban and community spaces has pervasive effects. The mixing of military and civilian spheres - in schools, businesses, entertainment and more - makes violence, hyper-masculinity, and hierarchical power structures feel normalized. Like the bureaucratic processes in Brazil, this everyday militarization risks inuring the populace to aggression as an acceptable way of being. Both authors reveal the ways in which marginalized groups, such as the urban poor and ethnic minorities, are the ones who are most seriously impacted by these processes. In the face of state aggression, environmental risks, economic uncertainty, and social disruption brought on by militarism and warfare, those who are already at a disadvantage endure the brunt of these negative consequences. They are the people most in need of public services and protection, yet they are also the most endangered and neglected, constantly. While I agree these are alarming trends, I'm not fully convinced militarism is an inevitable outcome of military presence, as Lutz suggests about Fayetteville. With strong civic institutions, community engagement, and ethical leadership, couldn't a military town also cultivate values like public service and discipline? That said, the warning from both authors is clear: when violence against vulnerable groups is institutionalized and normalized, it jeopardizes any society's claims to justice, human rights and democracy. Such a claim is, of course, undeniable. However, a question, one that is rather generic if I must confess, arose: How do the people who order the implementation of these violent tactics reach to the point where they find them to be acceptable? After all, they are people who happen to be occupying governmental positions. Lack of contact with the actual violence was presented as an explanation, but there is never only one catalyst to any phenomenon. "
      },
      {
        id: 2,
        title: "Food Security and Social Unrest in Mamluk Cairo: The Political Dynamics of Grain and Bread Riots",
        category: "Historical",
        author: "Edward Tashjian",
        date: "August 18, 2024",
        content: "In Cairo during the Mamluk era, the city's survival was intricately tied to a complex system of agricultural activities and trade routes...",
        fullContent:  "In Cairo during the Mamluk era, the city's survival was intricately tied to a complex system of agricultural activities and trade routes. Agriculture prospered in the outskirts of Cairo, specifically in the southern and western regions, where a variety of crops such as chickpeas, beans, melons, cucumbers, and kidney beans grew.1 The city's gardens and landscapes played a crucial role in producing a wide variety of fruits that were essential for sustenance.2 Most of the bulk food supplies, such as cereals, vital for Egyptian cuisine, originated from Egypt's rural areas, specifically Upper Egypt.3 Cairo's dietary intake also included livestock. Although sheep, but also mutton, meat was still expensive for city dwellers, they had better access to byproducts such as trotters and heads. In addition, a wide range of bird species, abundant in Lower Egypt, were captured and transported to Cairo, offering a diverse protein source. The variety of fish obtained from coastal areas and Nile tributaries, whether preserved in salt or fresh, added to the diversity of the food supply.4 Thus, it seems like food security should not have been an issue in Mamluk Cairo. The fact of the matter is different- particularly when it comes to grain and bread. This dietary staple has a lengthy record of often leading to unrest when its availability is disrupted. In certain regions, the urban poor relied on game meat, resorted to catching and consuming mice.5  To give some context, we will take a glimpse into the everyday food practices and habits of the people living in Mamluk Egypt. During that time, maintaining a kitchen at home was a privilege reserved for the affluent due to the substantial expenses involved and the inherent risks of indoor fires, as there were no effective means available for extinguishing them.6 Notably, the government palaces in the citadel of Cairo and the homes of Mamluk emirs, along with those of the elite, had kitchens with boasted running water—an amenity vital for hygiene and fire safety.7 Conversely, lower social strata typically did not cook at home; rank-and-file Mamluks received daily meals in the citadel while civilians often had their food prepared at shops or market stalls.8 Middle-class families who made enough money but were not well off and were with limited means cooked in modest kitchenettes without fire or running water, utilizing water vendors and market cooks for food preparation.9 The poor predominantly bought ready-made food from markets, served in inexpensive clay containers or acquired take-away meals, underscoring how kitchens were more than culinary spaces; they symbolized social status and resources, often linked to religious institutions established by ruling groups and managed through charitable endowments, waqfs.10 The word “waqf” is also used to refer to lands designated to support those same religious, but also social, institutions.11 Such was called one of the types of land in Mamluk Egypt. Some others were designated as khas-al-sultan, land that belonged to the Sultan himself.12 Lastly, the Mulk were lands or private properties owned by village chiefs and notables, officials and emirs, merchants and investors, or even the Sultan himself. 13 In general, no land was owned by the peasants who worked the land and were awarded the residues of the crops it produced.14 Whatever the distribution of rights, actual control of the physical crop tended to be concentrated in the hands of the sultan and the central diwan.15  By the late medieval period, most of the arable land in Egypt — both in the Nile Valley and the Delta — was state-controlled.16 The crops these lands produced were subject to state taxation and Mamluk emirs supported themselves based on their control of grain and agricultural produce.17 The Sultanate’s wealth and security came, in general, from agriculture as well.18 The Delta, akin to Upper Egypt, served as a grain-producing region. In crises, these grains might have been redirected to Cairo to replenish diminished reserves and stabilize prices.19 Conversely, during surplus periods, taxed grains from the Delta were often dispatched to other Mamluk provinces or traded with European partners.20 Importing food during crises, primarily grains, was a strategy employed to fulfill Egypt's population needs when the local food economy fell short.21 Large grain imports from various sources, including other Mamluk provinces, Mediterranean islands, and European kingdoms, played a crucial role in averting famine and maintaining civil stability.22 Grain riots, as discussed by Lapidus and Shoshan, were not merely expressions of discontent but reflections of dissatisfaction with governance, highlighting the complex relationship between pre-modern Muslim rulers and their subjects.23 Shoshan emphasizes these riots as conflicts threatening the regime's stability, underscoring the ruling elite's vested interest in averting such upheavals.24 Ensuring a stable food supply, particularly grain, wasn't solely a matter of sustenance for the populace but a critical concern for the regime's survival.25 The 15th-century inflation and food shortages posed severe threats to the ruling elite's stability, often leading to civil disturbances and rioting.26  The Egyptian economy relied heavily on grains, and diet on bread. Despite the abundance of land under Mamluk control and the efficient bureaucratic system they had; the resources available to them were limited. Storable commodities, such as grains, were part of these resources. Understanding the riots becomes clearer when we recognize how Cairo's population relied heavily on the Sultanate and its elites for their food supply, given the latter’s direct control and full access to most of the grain.27 The population‘s dependence was not limited to the distribution and supply of grains alone, as it extended to the cooking and serving of these grains as well. As was mentioned above, most of the population did not have kitchens to cook in at home and relied heavily on the local markets. It appears that a significant number of people purchased grain, brought it to millers for grinding, and then either completed the remaining steps themselves or delivered the prepared dough to bakers. Other individuals purchased bread that was already prepared. The fees for the services provided throughout this whole process were paid by the people of Cairo themselves.28 Therefore, it is evident that grain played a crucial role in shaping the relationship between the Mamluk ruler and subject, with the latter relying on the former to ensure a sufficient grain supply.29 Shoshan describes this relationship as being paternalistic.30 Thus, when the supply system malfunctioned, shortage of grain occurred or prices experienced increases, Mamluk society, and specifically the population of Cairo, was hit by crises. Such crises were multiple during the fourteenth and fifteenth centuries.31 It is only natural, in the presence of such dependency and multiple crises, that uprisings and riots were going to spark up. These riots that hit Mamluk Egypt are known as grain or bread riots. It was around 1350 when they emerged as a unique type of activity.32 The occurrence of food riots was not solely a result of spontaneous actions, but also had political characteristics as a response. Egyptians consistently turned bread crises into crises of confidence, urging the sultan, who had the authority to address the issue, to dismiss troublesome officials, regulate the emirs’ activities, and lower prices. Each grain crisis turned into a political battleground centered around the sultan.33 This obliged the Sultans to particularly focus on the well-being of the poor and to provide free grain or bread to them during times of crisis, while also opening his granaries and offering grain to his subjects at prices significantly lower than the market rates.34 All the above illustrates the frequent occurrence of grain and bread shortages in Mamluk Cairo, which led to social unrest and the emergence of grain or bread riots. These riots had a more profound political significance, going beyond mere displays of hunger-induced anger. They served as a means of protesting against governance and societal problems. The riots provided an opportunity for the people to express their dissatisfaction and raise concerns about governance, exposing the vulnerability of the socio-political system in times of food scarcity.  These crises also had a significant impact on the dynamics between the ruling elite and the general population. The ruling elite's management of grain production and distribution resulted in a situation where the general population became highly dependent on the regime for their sustenance. This made them vulnerable to any disruptions that could potentially occur in the grain supply chain. As a response to these crises, rulers frequently intervened by offering free or subsidized grain and bread, aiming to pacify the population and prevent additional unrest. The instances of unrest in Mamluk Cairo not only demonstrated the population's reliance on the ruling elite for food, but also underscored the intricate relationship between food scarcity, social stability, and political tensions."
      }
    ];

    let currentArticleIndex = 0;

    function loadPage(page) {
      const mainContainer = document.getElementById('main-container');
      mainContainer.innerHTML = '';

      switch(page) {
        case 'home':
          mainContainer.innerHTML = `
            <h2>Welcome to Stonemason</h2>
            <p>Explore our latest articles on history and politics.</p>
            <div class="featured-articles">
              ${articles.map(article => `
                <div class="article-card" onclick="loadArticle(${article.id})">
                  <h3>${article.title}</h3>
                  <p>${article.content.substring(0, 100)}...</p>
                  <span class="read-more">Read more</span>
                </div>
              `).join('')}
            </div>
          `;
          break;
        case 'about':
          mainContainer.innerHTML = `
            <h2>About Stonemason</h2>
            <p>Stonemason is an independent platform where historical and political articles and opinions are published by a diverse set of professionals.</p>
          `;
          break;
        case 'authors':
          mainContainer.innerHTML = `
            <h2>Our Authors</h2>
            <div class="author-profile">
              <img src="edward-tashjian.jpg" alt="Edward Tashjian" class="author-img-large">
              <h3>Edward Tashjian</h3>
              <p>Tashjian holds a Bachelor of Arts from the American University of Beirut. He currently works as a researcher at the Socio-Economic Justice Initiative-MAAN, in Beirut.</p>
            </div>
            <div class="author-profile">
         
            </div>
          `;
          break;
        case 'articles':
          loadArticle(articles[0].id);
          break;
      }

      updateSidebar();
    }

    function loadArticle(id) {
      const article = articles.find(a => a.id === id);
      if (!article) return;

      const mainContainer = document.getElementById('main-container');
      mainContainer.innerHTML = `
        <article id="article${article.id}" class="article">
          <h2>${article.title}</h2>
          <p class="publish-date">Published on: ${article.date}</p>
          <div class="article-full">
            <p>${article.fullContent}</p>
          </div>
          <div class="author-details">
            <img src="author-image${article.id}.jpg" alt="${article.author}" class="author-img">
            <h3>${article.author}</h3>
          </div>
          <div class="comments-section">
            <h3>Comments</h3>
            <ul id="comment-list${article.id}" class="comment-list">
              <!-- Comments will be added here -->
            </ul>
            <div class="comment-form">
              <input type="text" class="commenter-name" placeholder="Your Name" required>
              <input type="email" class="commenter-email" placeholder="Your Email" required>
              <textarea class="comment-input" placeholder="Write a comment..." rows="3"></textarea>
              <button onclick="postComment(${article.id})">Post Comment</button>
            </div>
          </div>
        </article>
      `;

      currentArticleIndex = articles.findIndex(a => a.id === id);
      updateSidebar();
    }

    function updateSidebar() {
      const articleList = document.getElementById('article-list');
      articleList.innerHTML = articles.map(article => `
        <li><a href="#" onclick="loadArticle(${article.id}); return false;">${article.title}</a></li>
      `).join('');
    }

    function navigateToPrevious() {
      if (currentArticleIndex > 0) {
        currentArticleIndex--;
        loadArticle(articles[currentArticleIndex].id);
      }
    }

    function navigateToNext() {
      if (currentArticleIndex < articles.length - 1) {
        currentArticleIndex++;
        loadArticle(articles[currentArticleIndex].id);
      }
    }

    function postComment(articleId) {
      const article = document.getElementById(`article${articleId}`);
      const nameInput = article.querySelector('.commenter-name');
      const emailInput = article.querySelector('.commenter-email');
      const commentInput = article.querySelector('.comment-input');
      const commentList = article.querySelector('.comment-list');

      if (nameInput.value.trim() === '' || emailInput.value.trim() === '' || commentInput.value.trim() === '') {
        alert('Please fill in all fields (Name, Email, and Comment) before posting.');
        return;
      }

      const newComment = document.createElement('li');
      newComment.innerHTML = `<strong>${nameInput.value}</strong> (${emailInput.value}): ${commentInput.value}`;
      commentList.appendChild(newComment);

      // Send email to stonemasonyetvart@gmail.com
      sendEmail(nameInput.value, emailInput.value, commentInput.value);

      // Clear the input fields after posting
      nameInput.value = '';
      emailInput.value = '';
      commentInput.value = '';
    }

    function sendEmail(name, email, comment) {
      // This is a placeholder function. In a real implementation, you would need to use a server-side script to send emails.
      console.log(`Sending email to stonemasonyetvart@gmail.com with details:
        Name: ${name}
        Email: ${email}
        Comment: ${comment}`);
      // In a real implementation, you would make an AJAX request to a server-side script here.
    }

    // Load the home page by default
    loadPage('home');
  </script>
</body>

</html>