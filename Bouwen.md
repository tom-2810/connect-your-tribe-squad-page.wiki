Met een for each loop kan ik meerdere members ophalen en in een template plaatsen. Hierdoor hoef ik maar één keer de html structuur te maken en verder aanvullen met opgehaalde data. Als een member bepaalde data niet heeft zoals een profiel foto of website link vang ik dit af.

```html
<div class="profile-image">
   <% if (member.avatar) { %>
      <img src="<%= member.avatar %>" alt="De avatar van <%= member.name %>" loading="lazy" onerror="this.src='/images/placeholder-avatar.jpg'"/>
      <% } else { %>
              <img src="/images/placeholder-avatar.jpg" alt="placeholder avatar" loading="lazy"/>
              <% } %>
</div>
```

En voor de GitHub link controleer ik of de opgehaalde link begint met `https://github.com/`. Zo ja? Dan is de link compleet en kan ik deze meteen plaatsen in de DOM. Zo niet, dan voeg ik dit nog even toe. Hier ga ik er dus wel van uit dat de member minimaal een GitHub name heeft opgegeven.

```html
<ul class="member-links">
   <% if (member.gitHubHandle) { %>
   <li class="github">
   <% if (new RegExp("/(https?:\/\/)?(github.com)\/").test(member.gitHubHandle)) {
   %>
      <a href="<%= member.gitHubHandle %>">
      <% }else{ %>
             <a href="https://github.com/<%= member.gitHubHandle %>">
             <% } %>
                   <img src="/images/svg/github.svg" alt="">
                    </a>
               </li>
                <% } %>

         <% if (member.website) { %>
         <li class="website"><a href="<%= member.website %>"><img
         src="/images/svg/website.svg" alt=""></a></li>
   <% } %>
</ul>