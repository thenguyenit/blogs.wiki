Acronyms of **Sass** are Syntactically Awesome Stylesheets. Sass is built with an ability to write CSS syntactically. You able to define the variable, function, inheritance,... and a special feature is a community, engineer contributes the neutral Stylesheets function or mixin for the community.
Saas helps the application has a well-organized stylesheets and write css faster.

Example:
```scss
/**
 * Nested Rules
 */
#main p {
  color: #00ff00;

  .redbox {
    background-color: #ff0000;
    color: #000000;
  }
}

/**
 * Variable
 */
$dangerColor: #ff0000;

.danger-box {
  color: $dangerColor
}

/**
 * Extend
 */
.error {
  border: 1px #f00;
  background-color: #fdd;
}
.seriousError {
  @extend .error;
  border-width: 3px;
}
```

is compiled to:
```css
/**
 * Nested Rules
 */
#main p {
  color: #00ff00;
}
#main p .redbox {
  background-color: #ff0000;
  color: #000000;
}

/**
 * Variable
 */
.danger-box {
  color: #ff0000;
}

/**
 * Extend
 */
.error, .seriousError {
  border: 1px #f00;
  background-color: #fdd;
}

.seriousError {
  border-width: 3px;
}
```



