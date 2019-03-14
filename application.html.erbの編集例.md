### admin/application.html.erb

```application.html.erb
<html>
  <head>
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>
    <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>

    <meta charset="UTF-8">
    <title>🐰</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
  </head>

  <body class="yu-theme-default">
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