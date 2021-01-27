# D3

## The problem
The thing with combining D3 and React is that they both want to manipulate the _DOM_ on their own terms. It's also easier to use D3 with regular JavaScript because fetching the data can be done in you're own way according to the teachers and other students. In React it's often conventional to fetch the data globaly and putting it into a _State_ so it can be used and altered throughout the rest of the application. Luckily there is a workaround for this which I will explain now

## The method

To integrate D3 into React I made a component which has all the code I previously wrote for Functional Programming and Frontend Data. To handle all the D3 code I made a new component called `Map.js`([see component](https://github.com/mbergevoet/frontend-applications/blob/master/react-app-one/src/components/Map.js)). I put all that code into the component and wrapped it in a function called `createMap()`. I execute the function using the `useEffect()` hook. <br>
In my _App.js_ I put the `<Map />` component inside an svg tag because this function only outputs `<g>` tags which need to be inside an svg tag. I don't use the useState hook to fetch my data from the endpoint because it proved to be more difficult. The current method is fetching the data in the same function as where the D3 map gets plotted. This method is a bit of a work around because D3 and react both want to manipulate the DOM as I said.
 
# Components

For my React app I haven't used many components. Appart from the map component I have a `Header.js` component and a `Controls.js` component for the buttons that control the map so far. I do see the benefit of using components in a large scale project where you also use State to fetch data. But for this use case I don't see the point in having lots of different components. 