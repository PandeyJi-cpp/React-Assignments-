Assignment-05 all questions solutions 😊.
sign for question '=>' for answer '->' ok👍

=>What are various ways to add images into our App? Explain with code examples

->ways to import an image:-

👉with normal html image tag 
# code -> 
`<img src="xyz" alt="xyz></img>`

👉importing local images in react.
# code->
`import{image} from./save/image`
`<img src={image} alt="xyz></img>`

👉requiring images directly.
# code->
`<img src={require("./save/image")} alt="xyz"></img>`
*Require->it is an function use to load files and modules mtlb ye hamare given path pe jitni bhi files aur modules hongi unhe as a url import krdega ok.*

👉background image with css.
# code->
`background-image: url('path/to/your/image.jpg')`

👉using picture tag.
# code-> 
      /*<picture>
      <source media="(min-width:800px)" srcSet="https://via.placeholder.com/400" />
      <img src="https://via.placeholder.com/200" alt="Responsive" />
    </picture>*/ 
    *basically it is used to represent mulptiple images at a source responsively.this current code explains that if screen size>=800px 400px image will get represents else 200px will get represents.*
👉using svg as component,if image is an SVG format then we can import and use it as an component.
# code->
/*
import {logo} from "./lala";

function App() {
  return (
    <div>
      <h1>SVG as Component</h1>
      <Logo width={100} height={100} />
    </div>
  );
}
*/

=>What would happen if we do console.log(useState())?

->useState() iss an array which consistes two value one state variable second ssetstatevariable function.initially the there is no value of variable,so the output will be [undefined,f()].
it only works in functional component.

=>How will useEffect behave if we don't add a dependency array ?

->If there is no dependency array, then the code written inside the useEffect hook will execute after every render of the component, including the initial render and all subsequent re-renders.

=>What is SPA?

->SPA stands for Single Page Application. It is a type of web application that works on a single page. Instead of loading new pages or tabs for different tasks, the content is dynamically updated by replacing components based on different routes, making the application faster and smoother.

=>What is difference between Client Side Routing and Server Side Routing?

->
# Client side routing->
👉Routing occurs in the browser without making a full network call.
👉Navigation is handeled using JS,often with the Link tag in frameworks like react.
👉The page does not reload,only the components change,making it faster.
# Server side routing->
👉Routing occurs by making a network request to a server.
👉Navgation is using standard <a>(anchor tag).
👉The server responds with a new HTML page,causing a full page reload.

                                                                   /*Assignment-05 Completed*/