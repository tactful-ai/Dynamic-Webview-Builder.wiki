Welcome to the WebviewBuilder wiki!
# Week 1 Discoveries
<html>
<body>
Each team member done a research on the available technologies and their best practice:

[Omar's research]((https://docs.google.com/document/d/1CQCnHHS-Cp3m0M8y1Bd5ORS07yeRLiQHDm6vklPaRX0/edit?usp=sharing))

[Veronika's Research](https://docs.google.com/document/d/1hHFt-azrgHFuhpfDlNs2Y4N9YtSDK_Gy_C3k-mifvsc/edit?usp=sharing)

Then we discussed what should we use to build the platform.

### Here is a summary of our discoveries 

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d0508925-7fff-f704-4d00-e87927bedd98"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -36pt;" aria-level="1"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;" role="presentation"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Frontend Framework&nbsp;</span></h1></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">

React.js | Vue.js | Angular
-- | -- | --
Great for component reusability and composition. | Easy to integrate and learn, suitable for various skill levels. | Comprehensive framework with built-in tools.
Offers flexibility but requires additional tool choices. | Integrated ecosystem with opinionated solutions for efficiency. | Two-way data binding aids real-time updates.
Strong community support and a wide range of third-party libraries. | Progressive integration into existing projects. | Offers a full-featured solution for larger and more complex projects.

</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">For a Dynamic WebView Builder project, utilizing React.js would be an excellent choice. React's strong community support, flexibility, and emphasis on component reusability align well with the requirements of seamlessly integrating dynamic web content into your project. Its Virtual DOM and efficient rendering mechanism ensure optimal performance, making it a powerful tool for crafting interactive and responsive user interfaces.</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d0508925-7fff-f704-4d00-e87927bedd98"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -36pt;" aria-level="2"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;" role="presentation"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Frontend structure&nbsp;</span></h1></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Frontend architecture refers to the way you organize your code, components, and files to create a maintainable and scalable front-end application.

1. Atomic Design:
   Atomic Design is a methodology introduced by Brad Frost that breaks down user interfaces into smaller, reusable components, following a hierarchical structure based on the atomic elements of design. These atomic elements are:
   - Atoms: Basic UI elements (e.g., buttons, inputs).
   - Molecules: Combinations of atoms (e.g., form groups).
   - Organisms: Assemblies of molecules (e.g., header, card).
   - Templates: Layout structures for placing organisms.
   - Pages: Actual instances of templates with real content.
![](https://miro.medium.com/v2/resize:fit:2000/1*V5oi-JrH4RlEQuYdVrQXig.png)

   This methodology encourages reusability, consistency, and a systematic approach to building UI components.


2. Component-based Architecture (React, Vue, Angular):
   Most modern frontend frameworks like React, Vue.js, and Angular inherently encourage a component-based architecture. In this approach, you break down your UI into reusable components, each responsible for a specific part of the user interface. This improves modularity, reusability, and maintainability.
Drawbacks:
* Breaking of component 
* Limited Customization Options
* High Maintenance 
* Degrade Readability

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d0508925-7fff-f704-4d00-e87927bedd98"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -36pt;" aria-level="3"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;" role="presentation"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">UI Library&nbsp;</span></h1></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-25a4a518-7fff-f8cc-f287-60ece9296cb1">

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-2c35c5ed-7fff-4901-9b5f-d07a2b8243e4"><div dir="ltr" style="margin-left:-8.25pt;" align="left">

Library / Framework | Key Features | Potential Issues
-- | -- | --
Ant Design (antd) | Rich set of components | May have a steep learning curve
| | Follows a consistent design system | Limited customization options
| | Supports internationalization (i18n) |  | 
|  | Great for enterprise applications |  |
| | Strong documentation and community support |  |
Material-UI (MUI) | Based on Google's Material Design principles | Can result in larger bundle size
| | Wide variety of customizable components | Over-customization can be complex
| | Good theming and styling options |  |
| | Extensive documentation and active community |  |

</div></b><!--EndFragment-->
</body>
</html>

</b><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-794b0934-7fff-d80c-7c57-fe1acc1c64cb"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -36pt;" aria-level="4"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;" role="presentation"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">CSS or SCSS&nbsp;</span></h1></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">

CSS | SCSS (Sassy CSS)
-- | --
Simple syntax with curly braces and semicolons. | Extension of CSS syntax.
Simple syntax with curly braces and semicolons. | Introduces variables and nesting for organized code.
Limited functions. | Offers more functions and custom functions.
Supports @import for importing styles. | Supports @import and extends styles with @extend.

</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">In conclusion, SCSS stands out as a robust and versatile choice for styling, particularly in extensive projects where structured organization and adaptability are crucial. On the other hand, CSS remains the fundamental building block of web design and is well-suited for smaller endeavors or scenarios that don't demand advanced functionalities like our project</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-794b0934-7fff-d80c-7c57-fe1acc1c64cb"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -36pt;" aria-level="5"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;" role="presentation"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">CSS architecture 
&nbsp;</span></h1></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">
CSS architecture refers to a systematic approach to organizing and structuring your CSS code for better maintainability, scalability, and collaboration among developers.
[CSS modules](https://github.com/css-modules/css-modules) will be used along with 

BEM (Block Element Modifier): BEM is a naming convention that encourages naming CSS classes based on their purpose and relationship within the HTML structure. It promotes modularity and reduces the chances of style conflicts.
![](https://en.bem.info/kFetIbKxQdABHhUecbic45Il0Bg.png)

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1d723bf6-7fff-05fd-58aa-31443b8d5ea8"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -36pt;" aria-level="6"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;" role="presentation"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Database</span></h1></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">

SQL | NoSQL
-- | --
Structured Query Language for relational databases. | Non-relational databases (e.g., document, key-value, graph).
Uses tables and predefined schema. | Schema-less, flexible, and scalable.
Ensures data integrity with ACID transactions. | Better for handling unstructured, variable, or rapidly evolving data.
Suitable for complex relationships and structured data. | Supports horizontal scaling and high availability.

</div><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">For a dynamic webview builder, </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">NoSQL</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> might be preferred due to its flexibility and scalability. As dynamic webviews can involve diverse content and interactions, a NoSQL database could handle varying data structures efficiently. However, the choice depends on factors like the specific data requirements, the scale of the project, and your team's familiarity with each technology.</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1d723bf6-7fff-05fd-58aa-31443b8d5ea8"><ol style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:decimal;font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;margin-left: -36pt;" aria-level="7"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;" role="presentation"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Wireframe</span></h1></li></ol><br /><div dir="ltr" style="margin-left:0pt;" align="left">
<body>

![](https://raw.githubusercontent.com/aconia-co/messenger-bot-webview-toolkit/master/img-res/builder_selectionlist_15in.png)
</body>

***

# The stack used:

* Frontend: React + Atomic structured 
* Backend: Node + Express
* Database: NoSQL MongoDB

***
# Projects Flow

1. User Interaction and Customization:
* Users access the webview builder platform.
* They interact with a user-friendly interface to customize their webviews.
* Customization options may include colors, fonts, layout, content, etc.

2. Data Collection and JSON Object:
* User's customization choices are collected through the UI.
* The collected data is structured into a JSON object.
* JSON object contains parameters describing user preferences and customization details.

3. Template Selection:
* The platform offers a set of pre-existing templates for webviews.
* Users select a template that suits their needs.

4. JSON Data and Template Integration:
* The JSON data is sent to the backend server.
* Server fetches the selected template and integrates the JSON data into it.
* Customization details from JSON are applied to the template's structure and styling.

5. Template Rendering and Generation:
* The server generates a complete HTML/CSS/JS page based on the selected template and integrated data.
* The rendered page reflects the user's customization preferences.

6. File Generation and Hosting:
* The generated webview page can be saved as an HTML file.
* Backend offers options to upload the file to a CDN (Content Delivery Network) or an S3 bucket (Amazon Simple Storage Service).
* Alternatively, the file can be served using Server-Side Rendering (SSR).

7. CDN/S3 Hosting or SSR:
* If CDN is chosen, the file is uploaded to a CDN service for optimized content delivery.
* If S3 bucket is chosen, the file is stored in the bucket, making it accessible through a URL.
* If SSR is chosen, the server renders the webview page on-demand and serves it directly.

8. Distribution and Sharing:
* Users receive a shareable link to their customized webview.
* The link points to the hosted webview file (on CDN, S3, or SSR).

***
# Sprint Planning
[Sprint 1](https://sleet-foe-386.notion.site/Web-view-Builder-Plan-996d62c5e66044fca3a29263fb0e791b)
[Next sprints](https://github.com/orgs/tactful-ai/projects/10/views/1)
</body>
</html>