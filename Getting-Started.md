# Getting Started

The Cocos2d-html5 V4 source code comes in two different breeds: Javascript and Typescript.

## Javascript

All source code is already available in **dist/all.js** or  **dist/all.min.js** files. They are a direct transpilation from the Typescript source code and will always be available in its final stable version.

To start your projects, include this file into an html file and you are ready to go. For example:

``` html
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title>Cocos2d-html5 example.</title>
    <script src="dist/all.js"></script>
</head>
<body>

<script>
   // Write your scripts here
</script>
```

## Building the project contents

Common to building the Javascript files, or the Javascript library file or the documentation, you must ensure to follow these steps:

`1. Install nodejs`

`2. Install npm`

`3. Execute the script **setup.sh** found in the project root folder`

### Building a fresh javascript version.

The project comes with some script files to build a fresh javascript source code version. This step is not necessary though. To build the Javascript library, execute the following steps:

`cmd/cocosjs --build`

To manually build the js code, a file **src/all.ts** is maintained. To build all intermediate .js files, execute:

`tsc -d -t ES5 --outDir js dist/all.ts ./lib/webaudio/webaudio.d.ts`

The result will be a **js** folder with all the Typescript files transpiled to Javascript.

### Project documentation

The javascript documentation can be found in the folder **doc-js**.

To build a fresh documentation copy, execute from the project root:

`cmd/cocosjs --doc`

## Typescript

All source code is written in Typescript, and then transpiled into Javascript before pushing to the repo. 

A **all.d.ts** file can be found in the **dist** folder. 