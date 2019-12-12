# Create React App (CRA) vs. Next.js vs. Gatsby

**Create React App** - It's plain simple and generates HTML code needed to render on the client side. "All heavy lifting is done in the browser". 

**Next.js** - Somewhat similar to Create React App, but supports server-side rendering. What it basically means is that necessary HTML code is generated from the server itself, based on the URL. So the browser is receiving pre-rendered HTML code, not an empty 'div'. 

**Gatsby** - While CRA does client-side rendering and Next.js does server-side rendering, Gatsby is more of a "Static Site Generator". These generators build "HTML" code during the "build". Everything is done in the "build" process. 

## More on Next and Gatsby
**Similarities**:
- Generate very performant websites
- Creates SPA out of the box
- Creates solid SEO out of the box
- Great developer experience 

**Differences**:
- Gatsby is a static site generator tool; it doesn't use a server. Next is a tool for server-side rendered pages; it requires a server to be able to run. 
- Gatsby dictates how you should handle data in your app; Next does not dictate that. 

**When should I use Gatsby?**
- Good for websites that doesn't "grow" too much
- Deploy a site with old data 
- Having static data 

**When should I avoid Gatsby?**
- If you have lots of content
- If you expect your content to grow a lot over time 
