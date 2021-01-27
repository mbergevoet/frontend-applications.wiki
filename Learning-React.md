# Getting Started

To start learning React I began by watching a tutorial of an hour to understand the basics of the framework. The reason for this is I find things much easier to understand when someone explains it instead of me reading the documentation. I did check that out in the beginning of course but as I said, I found it quite difficult to understand all the things it explained. While working on the code for this course I also used a lot of random articles and stackoverflow posts to fix issues I was having which I ran into constantly.

All the way down the page I made a list of all the resources I used to make this assignment.

# Create React App

To jumpstart a react project you can using a command called:
```
npx create-react-app
```
This will automaticly create all the necessary files and folder structure to get started with a new react app. <br>
You start by making components and scripts. Usualy you also have to import a lot of files and features of React.

# Adding components

A basic component looks like this:

```js
import React, { useEffect, useRef, useState } from 'react';
import otherComponent from './components/otherComponent';
import differentComponent from './components/differentComponent';

function basicComponent() {

// Space for useState, useEffect and useRef

  return (
    <otherComponent>
      <div>
        <differentComponent />
      </div>
    </otherComponent>
  );
}
export default basicComponent;
```
For each component you have to import react again to use things like useState, useEffect and useRef. It's also possible to  import other components and have that be the wrapper to other elements (as seen with otherComponent in the example above). You can also just simply load them in with a single tag (as seen with differentComponent). At the end of every component the whole this is being exported on the last line. 

# Resources used

- React JS Crash Course (2019): https://youtu.be/sBws8MSXN7A
- React documentation: https://reactjs.org/docs/getting-started.html
- Using React (Hooks) with D3 playlist: https://www.youtube.com/watch?v=Y-ThTzB-Zjk&list=PLDZ4p-ENjbiPo4WH7KdHjh_EMI7Ic8b2B&index=2
- Learn useState In 15 Minutes: https://youtu.be/O6P86uwfdR0
- Learn useEffect In 13 Minutes: https://youtu.be/0ZJgIjIuY7U
- Learn useRef in 11 Minutes: https://youtu.be/t2ypzz6gJm0