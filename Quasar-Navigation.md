### Router Configuration
```
//quasar.config.js
vueRouterMode: 'history', //http://localhost:9001/about
               'hash',    //http://localhost:9001/#/about
```
Sample Route
```
//router/routes.js
const routes = [
  {
    path: '/',
    component: () => import('layouts/MainLayout.vue'),
    children: [
      { path: '', component: () => import('pages/IndexPage.vue') },
      { path: 'about', component: () => import('pages/AboutPage.vue') },
      { path: 'myprojects', component: () => import('pages/MyProjectsPage.vue') },
      { path: 'resume', component: () => import('pages/ResumePage.vue') },
      { path: 'contactme', component: () => import('pages/ContactMePage.vue') },
    ]
  }
```
Get Router Console Log
```
//router/index.js
  Router.beforeEach((to, from, next)=>{
    console.log(to);
    document.title = to.name //Change Page Title
    next();
  })
```
Prevent Page Refresh
```
//src/components/EssentialLinks.vue
 <!-- <q-item
    clickable
    tag="a"
    target="_self"
    :href="props.link"
  > -->
<!-- Quasar by default using Vue Router to use router-link -->
  <q-item
    clickable
    tag="router-link" 
    :to="props.link"
```
Access Route Values
```
 <q-toolbar-title>
    {{ $route.name }}
</q-toolbar-title>
```
### Troubleshoot
Adding "fullscreen" class in q-page may cause q-item clickable not to work
```
<q-item clickable></q-item>
```
```
<q-page class="fullscreen">
</q-page>
```