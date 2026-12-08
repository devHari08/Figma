# Ex08 Event Registration Web Application
## Date:8.12.26

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
Page 1:

index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="image" src="img/image-1.png" />
<div class="text-wrapper" >SEC Aurora Night</div>
<div class="rectangle" ></div>
<div class="div" >REGISTER NUMBER:</div>
<img class="img" src="img/rectangle-3.svg" />
<div class="password" >PASSWORD:</div></div>
</body>
</html>


globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Irish Grover-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Irish Grover-Regular";
  src: local("Irish Grover-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}


styles.css

.android-compact {
  background-color: #f5f5dc;
  width: 100%;
  min-width: 740px;
  min-height: 1321px;
  position: relative;
}

.android-compact .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 740px;
  height: 1321px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 214px;
  left: 47px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #0ad74e;
  font-size: 80px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle {
  position: absolute;
  top: 457px;
  left: 19px;
  width: 695px;
  height: 63px;
  background-color: #d9d9d9;
  border-radius: 25px;
}

.android-compact .div {
  position: absolute;
  top: 471px;
  left: 36px;
  width: 393px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 37px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .img {
  position: absolute;
  top: 619px;
  left: 17px;
  width: 697px;
  height: 62px;
}

.android-compact .password {
  position: absolute;
  top: 632px;
  left: 36px;
  width: 393px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 37px;
  letter-spacing: 0;
  line-height: normal;
}

PAGE2:

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="image" src="img/image-1.png" />
<div class="text-wrapper" >SEC Aurora Night</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="REGISTER-NUMBER" >Aurora Night Specials</div>
<div class="disco" >DJ Party</div>
<div class="disco-2" >Free Food</div>
<div class="disco-3" >Special Guests</div></div>
</body>
</html>


global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Irish Grover-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Irish Grover-Regular";
  src: local("Irish Grover-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Italiana-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Italiana-Regular";
  src: local("Italiana-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}




style.css

.android-compact {
  background-color: #f5f5dc;
  overflow: hidden;
  width: 100%;
  min-width: 740px;
  min-height: 1321px;
  position: relative;
}

.android-compact .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 740px;
  height: 1321px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 155px;
  left: 47px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #0ad74e;
  font-size: 80px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle {
  top: 535px;
  left: 89px;
  position: absolute;
  width: 562px;
  height: 53px;
  background-color: #d9d9d9;
  border-radius: 25px;
}

.android-compact .div {
  top: 623px;
  left: 85px;
  position: absolute;
  width: 562px;
  height: 53px;
  background-color: #d9d9d9;
  border-radius: 25px;
}

.android-compact .rectangle-2 {
  top: 706px;
  left: 85px;
  position: absolute;
  width: 562px;
  height: 53px;
  background-color: #d9d9d9;
  border-radius: 25px;
}

.android-compact .REGISTER-NUMBER {
  position: absolute;
  top: 266px;
  left: 140px;
  width: 523px;
  font-family: "Italiana-Regular", Helvetica;
  font-weight: 400;
  color: #ff0000;
  font-size: 80px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .disco {
  position: absolute;
  top: 535px;
  left: 263px;
  width: 534px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .disco-2 {
  top: 623px;
  left: 236px;
  position: absolute;
  width: 534px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .disco-3 {
  top: 706px;
  left: 206px;
  position: absolute;
  width: 534px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}



```

## OUTPUT:

<img width="3000" height="3000" alt="figma final" src="https://github.com/user-attachments/assets/d795c282-d68f-4577-9988-db6a09ff51d0" />



## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
