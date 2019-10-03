# Advanced CSS CheatSheet

## by Ninna

### Table of Contents

1. [Sass Features](#sass-features)
1. [Sass Syntax](#sass-syntax)
1. [Sass Functionality](#sass-functionality)
1. [Variables](#variables)
1. [Mixins](#mixins)
1. [Nesting](#nesting)
1. [Extends](#extends)
1. [Functions](#functions)
1. [Variables](#variables)
1. [Variables](#variables)



### Sass Features

1. **Variables**
   * _reusable values_--> colors, font-sizes, spacing
1. **Nesting**
   * for _nesting selectors_ inside on another for less code
1. **Operators**
   * for _mathematical operations_ inside CSS
1. **Partials and imports**
   * to write CSS in _diff files_ and import them all into one single file
1. **Mixins**
   * for writing _reusable pieces_ of CSS code
1. **Functions**
   * similar to Mixins, but its value _can be used later_
1. **Extends**
   * to make dif selectors _inherit declarations_ that are common to all of them
1. **Control directives**
   * to write complex code using _conditionals_ and _loops_

### Sass Syntax

1. Sass syntax

   ```css
    .navigation
      list-style: none
      float: left
      & li
        display: inline-block
        margin-left: 30px
   ```

1. SCSS Syntax

   ```css
    .navigation {
      list-style: none;
      float: left;
      & li {
        display: inline-block;
        margin-left: 30px;
      }
    }
   ```

### Sass Functionality

1. **Comments**
   * // inline comments

### Variables

1. **Declaration** _$name: value;_

### Mixins

1. **Mixin declaration**

   ```css
    @mixin ime(argument){
      /*sta god*/
    }
   ```

1. **Mixin call**

   ```css
    @include ime(argument);
   ```

### Nesting

1. Inside one class declaration we can put nested classes, just **indent** them
1. When we need deeper nesting we can put **&** sign which represents all the _path_ to that element

### Extends

when we have same principals in multiple selectors

1. **Declaring it**

   ```css
    %ime{
      /*sta god*/
    }
   ```

1. **Calling it***

   ```css
    @extend %ime;
   ```

### Functions

1. **Declaring runctions**

   ```css
    @function ime(arg1, arg2){
      @return ;
    }
   ```

1. **Function call**

   ```css
    ime(arg1, arg2) * 1 jedinica;
   ```

1. **Color functions**
   * darken(color, percentage);
   * lighten(color, percentage);<!-- TOC -->autoauto- [Advanced CSS CheatSheet](#advanced-css-cheatsheet)auto  - [by Ninna](#by-ninna)auto    - [Table of Contents](#table-of-contents)auto    - [Sass Features](#sass-features)auto    - [Sass Syntax](#sass-syntax)auto    - [Sass Functionality](#sass-functionality)auto    - [Variables](#variables)auto    - [Mixins](#mixins)auto    - [Nesting](#nesting)auto    - [Extends](#extends)auto    - [Functions](#functions)autoauto<!-- /TOC -->