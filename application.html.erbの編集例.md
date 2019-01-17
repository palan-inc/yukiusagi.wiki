### admin/application.html.erb

```application.html.erb
<html>
  <body>
    <%= render 'admin/shared/header' %>
    <article>
      <%= render 'admin/shared/sidebar' %>
      <main>
        <%= yield %>
      </main>
    </article>
  </body>
</html>
```