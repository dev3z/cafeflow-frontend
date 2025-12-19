# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh


#at backend in app.js
##add 0.0.0.0
-----------
// Server
````
app.listen(PORT,'0.0.0.0', () => {
    console.log(`☑️  POS Server is listening on port ${PORT}`);
})
````
---------



##Find this section:
```
app.use(cors({
    credentials: true,
    origin: ['http://localhost:5173']
}))
````
-----------------------------------------
##Change it to
```
app.use(cors({
    credentials: true,
    origin: ['https://cafeflow-mu.vercel.app', 'http://localhost:5173']
}))
````

