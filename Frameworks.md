# Different frameworks

This course all started with choosing and researching three frameworks to possibly use. <br>
Those options were; 
- Vue
- React
- Svelte 

# What is a framework?

Instead of using static content and pages like with HTML, a framework is able to dynmicly render data and content by manipulating the DOM and using a thing called _State_. State is used to store the data you want to display in your framework. It can be altered and updated by things you do in your framework such as going to another page, clicking a button, filling out a form etc. <br>
A framework also makes writing complex code easier and makes it so you don't have to work entirely from scratch. There are already ways in the framwork to accomplish certain things. It also allows you to reuse code with _Components_. <br>
With components you split up the rendering logic which makes for cleaner and better to understand code. You can style components individually inside the component itself to avoid having to use global styles and end up with a long css file where things are hard to find. <br>
And there is also a thing called _Props_ also known as propperties. This makes it possible to pass data to other componets that are higher or lower in the DOM hierarcy. You can also pass through things as functions or variables. This is usefull when you have a button inside a component but you want to access the button to make an onClick event, you can access it through props. <br>
[source](https://skillcrush.com/blog/what-is-a-javascript-framework/#whatis)

## [🟩 Vue](https://vuejs.org/)

**What is Vue**

> Vue (pronounced /vjuː/, like view) is a progressive framework for building user interfaces. Unlike other monolithic frameworks, Vue is designed from the ground up to be incrementally adoptable. The core library is focused on the view layer only, and is easy to pick up and integrate with other libraries or existing projects. On the other hand, Vue is also perfectly capable of powering sophisticated Single-Page Applications when used in combination with modern tooling and supporting libraries. <br>
[source](https://vuejs.org/v2/guide/) 

**Pros**
- Tiny file size
- A virtual DOM
- Easiest framework to pick up
- Solid tooling ecosystem

**Cons**
- Limited resources
- Language barrier
- Lack of experienced developers

[source](https://www.altexsoft.com/blog/engineering/pros-and-cons-of-vue-js/)

## [🟦 React]()

**What is React**

> React makes it painless to create interactive UIs. Design simple views for each state in your application, and React will efficiently update and render just the right components when your data changes. <br>
We don’t make assumptions about the rest of your technology stack, so you can develop new features in React without rewriting existing code. <br>
React can also render on the server using Node and power mobile apps using React Native. <br>
[source](https://reactjs.org/)

**Pros**
- Large community
- Reusable components
- A virtual DOM
- Long lifecycle due to Facebook

**Pros**
- High pace of development
- Lack of conventions
- Steep learning curve

[source](https://brainhub.eu/blog/pros-and-cons-of-react-js/)

## [🟥 Svelte](https://svelte.dev/)

**What is Svelte**
> Svelte is a tool for building fast web applications. <br>
> It is similar to JavaScript frameworks such as React and Vue, which share a goal of making it easy to build slick interactive user interfaces. <br>
> But there's a crucial difference: Svelte converts your app into ideal JavaScript at build time, rather than interpreting your application code at run time. This means you don't pay the performance cost of the framework's abstractions, and you don't incur a penalty when your app first loads. <br>
> You can build your entire app with Svelte, or you can add it incrementally to an existing codebase. You can also ship components as standalone packages that work anywhere, without the overhead of a dependency on a conventional framework. <br>
> [source](https://svelte.dev/tutorial/basics)

**Pros**
- Less code
- No virtual DOM 
- True reactiveness

**Cons**
- No settled ecosystem
- No type checking
- Confusion in variable names and syntax
- Small community

[source 1](https://www.ideamotive.co/blog/what-should-you-know-before-using-svelte-part-1) <br>
[source 2](https://www.ideamotive.co/blog/what-should-you-know-before-using-svelte-part-2)


# Choosing a framework

After talking with my support group about it I decided to pick React. The reason for this was that there is a lot of documentation for React available and the chance of finding solutions for your problems is much higher since it's used on such a large scale. Also the life cycle of this framework is probably much longer as it's owned and used by Facebook. It is said that it is easy to understand for new commers. Vue was also a good option but two students from my support group chose Vue already. That framework is also easier for beginners. Svelte is more advanced and barebones which makes it a very powerfull framework but also harder to understand for people who are new to frameworks.
