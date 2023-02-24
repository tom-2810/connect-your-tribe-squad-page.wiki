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