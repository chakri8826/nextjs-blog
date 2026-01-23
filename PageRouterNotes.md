## Client-Side Navigation: (CHAPTER-8)
Client-side navigation means that the page transition happens using JavaScript,
which is faster than the default navigation done by the browser.

Next.js Link —  
Link -> does client-side navigation (SPA style).
It does NOT reload the entire page from the server.
The browser keeps the same document and only swaps components.
Navigation is faster because JS handles it.
If you use a normal a href="", that does full page reload. --> It feels slower

BENEFITS->

Next.js automatically optimizes your application for the best performance by code splitting (Next.js does code splitting automatically, so each page only loads what’s necessary for that page.) , 

client-side navigation, and prefetching (in production).

You create routes as files under pages and use the built-in Link component. No routing libraries are required.(React required Library(react router dom))


## CHAPTER-9:
What is one benefit of using CSS Modules?
Generate unique class names to avoid name collisions

### Image
Next.js also has support for Image Optimization by default. This allows for resizing, optimizing, and serving images in modern formats like WebP when the browser supports it.

Script -> next/script is an extension of the HTML script element and optimizes when additional scripts are fetched and executed.
Script
        src="https://connect.facebook.net/en_US/sdk.js"
        strategy="lazyOnload"
        onLoad={() =>
          console.log(`script loaded correctly, window.FB has been populated`)
        }

strategy-> controls when the third-party script should load. A value of lazyOnload tells Next.js to load this particular script lazily during browser idle time
onLoad-> is used to run any JavaScript code immediately after the script has finished loading. In this example, we log a message to the console that mentions that the script has loaded correctly

# CSS types
Sass(Syntactically Awesome Style Sheets) which allows you to import .css and .scss(Sassy CSS) files.
PostCSS libraries like Tailwind CSS.
CSS-in-JS libraries such as styled-jsx, styled-components, and emotion

## In pages router
If we import global.css from styles folder in _app.js it will be applied for all those files in pages folder


## Pre-rendering
By default, Next.js pre-renders every page. This means that Next.js generates HTML for each page in advance, instead of having it all done by client-side JavaScript. Pre-rendering can result in better performance and SEO.
Each generated HTML is associated with minimal JavaScript code necessary for that page. When a page is loaded by the browser, its JavaScript code runs and makes the page fully interactive. (This process is called hydration.)
--> If your app is a plain React.js app (without Next.js), there’s no pre-rendering,

## pre-rendering Types -> Static Site Generation(SSG) and Server-side Rendering.(SSR)
 The difference is in when it generates the HTML for a page.

#### Static Generation --> is the pre-rendering method that generates the HTML at build time. The pre-rendered HTML is then reused on each request.
#### Server-side Rendering --> is the pre-rendering method that generates the HTML on each request.

In development mode (when you run npm run dev or yarn dev), pages are pre-rendered on every request. This also applies to Static Generation to make it easier to develop. When going to production, Static Generation will happen once, at build time, and not on every request.

## When to Use Static Site Generation v.s. Server-side Rendering
We recommend using Static Generation (with and without data) whenever possible because it is faster.
 
You should ask yourself: "Can I pre-render this page ahead of a user's request?" If the answer is yes, then you should choose Static Generation.

On the other hand, Static Generation is not a good idea if you cannot pre-render a page ahead of a user's request.

In that case, you can use Server-side Rendering. It will be slower, but the pre-rendered page will always be up-to-date. Or you can skip pre-rendering and use client-side JavaScript to populate frequently updated data.

for some pages, you might not be able to render the HTML without first fetching some external data. Next.js supports this case — 

### Static Site Generation with data:
We can achieve it by,
#### getStaticProps()
Runs at build time in production, and…
Inside the function, you can fetch external data and send it as props to the page.

Essentially, getStaticProps allows you to tell Next.js: "Hey, this page has some data dependencies — so when you pre-render this page at build time, make sure to resolve them first!" 

Note: In development mode, getStaticProps runs on each request instead.
getStaticProps only runs on the server-side.

### Why SSG as we have SSR for fetching data:
SSG is used When the data does NOT change for every request.  
EX: Blog posts, Product listings

SSR is used When data changes for every request or depends on user identity.  
Ex: Dashboard (user-specific),Personalized feed


In development (npm run dev or yarn dev), getStaticProps runs on every request.    
In production, getStaticProps runs at build time. However, this behavior can be enhanced using the fallback key returned by getStaticPaths    
getStaticProps can only be exported from a page. You can’t export it from non-page files.


### Server-side Rendering:
getServerSideProps()-->method is used for SSR  
You should use getServerSideProps only if you need to pre-render a page whose data must be fetched at request time. Time to first byte (TTFB) will be slower than getStaticProps because the server must compute the result on every request, and the result cannot be cached by a CDN(Content Delivery Network) without extra configuration.


### Client-side Rendering:
🔥 The REAL Meaning
✔ CSR = Rendering happens on the client
The server does NOT pre-render the HTML with data
The server only sends an empty/basic HTML page + JS bundle
The browser fetches data and builds UI   

💥 KEY POINT:  
SSR = sends HTML with data  
CSR = sends HTML without data (client fetches) --> Initially only html is shown after that the fetched data is shown dynamically


## Pages that begin with [ and end with ] are dynamic routes in Next.js.

### In pages/posts/[id.js]

BUILD TIME
----------
getStaticPaths()
getStaticProps({ id: 'hello-world' })
HTML created

RUNTIME (USER CLICK)
--------------------
Serve ready-made HTML
Hydrate with React

The required id is already fetched so when clicked just it is served directly, it is passed as postData for the post function by getStaticProps()
(Hydration is the process where React attaches JavaScript behavior to already-rendered HTML.)

In client-side React, data fetching and rendering happen in the browser after JavaScript loads. In Next.js, data can be fetched on the server or at build time, so the user receives pre-rendered HTML with data already present, improving speed and SEO. So in Next.js, the hydration work is less compared to client-side React.


## API Routes
API Routes let you create an API endpoint inside a Next.js app.