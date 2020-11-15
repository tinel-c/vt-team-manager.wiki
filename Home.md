Welcome to the vt-team-manager wiki!

## How to create a page
* Step 1 - configure the route to the page inside `index.js`

```javascript
app.get("/", (req, res) => {
  res.render("index", { 
        title: "Dashboard", 
        userLogin: loginIdUser, 
        userLoggedIn: true, 
        page: "Dashboard", // name of the page that will apear on the page
        link: "dshboard" // the actual link and id of the navigation
        });
});
```
* Step 2 - configure the link in the `views\side-navigation.pug`
```pug
          li#dashboard.nav-item 
            ^
            |_ a li with the id configured inside the routing 
            a.nav-link.active(href='/')
              i.ni.ni-tv-2.text-primary
              span.nav-link-text Dashboard
```
## Authentification with cookies

### Applied guides
[Authentification guide](https://www.digitalocean.com/community/tutorials/nodejs-jwt-expressjs)

[Cookie authentification guide](https://medium.com/@keikaavousi/nodejs-authentication-with-jwt-and-cookies-3fb1c8c739ba)

