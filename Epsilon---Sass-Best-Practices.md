_This best practice document was authored by Colin Bayer and Greg Macchi for Epsilon._

This is an outline of the standardized best practices for CSS pre-processor Sass/Scss that we use in all code developed and maintained by the front-end team.
# Goal
**All code in any code-base should look like a single person typed it, no matter how many people contributed.**

# General Notes
 * Use SCSS version of Sass.  This is so if needed, vanilla CSS can be imported into partials and still compile.
 * Documentation can be found here: [http://sass-lang.com/](http://sass-lang.com/documentation/file.SASS_REFERENCE.html)
 * Compass provides a well developed library of useful mixins [http://compass-style.org/](http://compass-style.org/)
 * Bootstrap provides a version of its framework in [Sass](http://getbootstrap.com/css/#sass). Also see [repo on GitHub](https://github.com/twbs/bootstrap-sass)  

## Table of Contents ##

 * [Compiling From SCSS to CSS](#compiling-from-scss-to-css)
 * [Limit Nesting](#limit-nesting)
 * [Naming Conventions](#naming-conventions)
 * [SCSS Formatting](#scss-formatting)
	 * [Responsive classes](#responsive-classes)
 * [File & Directory Structure](#file--directory-structure)
  * [Recommended Directory Structure](#recommended-directory-structure)
		* [Base Directory](#base-directory)  
          * [Variables](#scss-variables)  
            * [Colors & Theme Variables](#colors--theme-variables)
            * [Grid / Structure Widths](#grid--structure-widths)
            * [Bootstrap Override Values](#bootstrap-override-values)
            * [Responsive Breakpoints](#responsive-breakpoints)
        * [Layouts Directory](#layouts-directory)
        * [Pages Directory](#pages-directory)
        * [Components Directory](#components-directory)
        * [Utilities Directory](#utilities-directory)


# Compiling From SCSS to CSS

Sass requires Ruby to compile into CSS that can be used by the browser, which should already be installed on your Mac or easily can be installed on a Windows machine.  These instructions are beyond the scope of this document, so if you're running into issues speak to your manager or dev lead.

If you don't want to (or can't) use Ruby / Compass to compile SASS, you can use other compilers:

- [Node-Sass](https://github.com/sass/node-sass) - a Node compiler that is linked to a C# / C++ compiler called [libsass](https://github.com/sass/libsass).
- If using Gulp, you can use [Gulp-Sass](https://github.com/dlmanning/gulp-sass) - it adds tasks to compile in your Gulp project and uses the libsass compiler.
  - Another alternative is [Gulp Ruby Sass](https://github.com/sindresorhus/gulp-ruby-sass) which works with Gulp, and uses the Ruby compiler. This may be a useful alternative if Gulp-Sass isn't working correctly
- If using Grunt, you can use [Grunt-Sass](https://github.com/sindresorhus/grunt-sass) -  it adds tasks to compile in your Grunt project and uses the libsass compiler.

# Limit Nesting

Sass lends itself to easily nest selectors as a module is developed. This can lead to over-specificity and overall bloat.
From [http://compass-style.org/help/tutorials/best_practices/](http://compass-style.org/help/tutorials/best_practices/):
> “There is no need to exactly mimic your document structure in your css. Instead nest only deep enough that the selector is unique to that part of the document. For instance, don't use table thead tr th when a simple th selector will suffice.” 

A basic rule of thumb: don't nest more than 3 rules deep.  There may be cases where you will have to nest deeper than that, but try and keep it reasonable.

Example:

*Good:*
```scss
.widget {
	font-size: 11px;
	.sub-component {
		padding: 10px;
		strong {
			color: $blue;
		}
	}
}
```

*Bad:*
```scss
.widget {
	font-size: 11px;
	.sub-component {
		padding: 10px;
		nav {
			ul {
				li {
					a {
						strong {
							color: $blue;
						}
					}
				}
			}
		}
	}
}
```

# Naming Conventions

Please use dashes in class and ID names instead of underscores or camel-case:

```scss
.video-player {
 
}

.log-in-area {

}
```

Using dashes aligns with general CSS (both pseudo-classes and rules use dashes), Bootstrap and Compass conventions.

A notable exception is if you're working on a Sitecore project and there are conflicts with .net IDs requiring camelCase to hook elements into the backend. 

# SCSS Formatting

Separate multiple selectors by returns:

*Good:*
```scss
.selector-one,
.selector-two {
  // rules
}
```

*Bad:*
```scss
.selector-one, .selector-two {
  // rules
}
```

Rules should be on separate lines:

*Good:*
```scss
.selector-one {
	font-weight: bold;
	font-size: 12px;
}
```

*Bad:*
```scss
.selector-one {font-weight: bold; font-size: 12px;}
```
## Responsive classes
Write your responsive styles close to desktop classes to keep all styles for a given element in same area. We recommend this approach for better legibility and clarity. In the example below, there is a mixin named 'responsive' being called with parameter 'lessthanlarge.'  These parameters are associated with breakpoint variables defined in _variables.scss. See [responsive breakpoints](#responsive-breakpoints)
```scss

h2 {
 font-size: 24px;
	 @include responsive(lessthanlarge) {
		font-size: 18px;
	}
}
```

# File & Directory Structure
Split your styles into multiple files within descriptive folders. This allows to keep code concise and in easy to understand smaller units. It also is helpful in avoiding code collisions when working with other developers on a project.  

## Recommended Directory Structure

Store your .scss files in a `/scss/` directory. 

Create a [main.scss](#mainscss) file inside this folder that imports all of the smaller, more modular scss files (partials).   Sass will compile all the partials into a CSS file called main.css that you load inside your layout.

SCSS Partials are SCSS files that are prepended with the underscore (examples: _header.scss, _button.scss, _contact-us.scss).  Any SCSS file with the underscore prefix will **not** compile into their own css file, so it is important to remember to include the underscore.

Your  `/scss/` directory should look similar to this:

```
base/
  _variables.scss
  _type.scss  
  _global.scss
  _form.scss
  _bootstrap.scss // if applicable!
layout/
  _layout.scss
  _grid.scss
  _nav.scss
  _header.scss
  _footer.scss
pages/
  _page-1.scss
components/ 
  _widget.scss
utilities/
  _mixins.scss
  _utilities.scss
main.scss
```
<a name="mainscss"></a>A main.scss example:
```scss
// Reset
@import "compass/reset";

@import "base/variables";

// Utilities
@import "utilities/mixins.scss";
@import "utilities/utilities.scss";

// Global
@import "base/global";
@import "base/type";
@import "base/forms";

// Layout
@import 'layout/grid';
@import 'layout/nav';
@import 'layout/footer';

// Components
@import 'components/buttons';
@import 'components/tabs';

// Pages
@import "pages/homepage";
@import "pages/contact-us";
```

### Base Directory

The Base directory should contain files that set up your project and scaffold the structure. All base rules should target elements, and avoid targeting class names - consider this to define default styling for the project.

**_variables.scss** should not contain any style information, but is a file for variables only.  Other partials will reference variables that you set in this file. [Read more about variables here](#scss-variables).

**_type.scss** contains basic typographic information about elements on the page. For example, if all paragraphs require a specific font-face, font-size and color, set it in this file.  Do not specify **class-level** declarations in this file.  This file sets your global typographic baseline.

**_form.scss** contains baseline styles for forms. You may only have a single form on your site, in which case this may be all you need, and can include layout or specific styles. If you have multiple forms inside of multiple components, simply define your baseline styles here, such as settings for the fields, fieldsets, labels, buttons, etc.

**_global.scss** contains basic style information about elements on the page. For example, if all **article** elements require specific padding, set it in this file.  Do not specify **class-level** declarations in this file. 

**Using Bootstrap?**

If you're using Bootstrap, add an additional file into the Base Directory:

**_bootstrap.scss** contains references to Twitter Bootstrap partials that may live in a vendor folder or a Bower Components / NPM Modules folder.  This allows you to easily add / remove Bootstrap components as needed, instead of importing *all* of Bootstrap. 

**Note: Overriding Bootstrap Default Values**:  
It's important to load your _bootstrap partial *after* your _variables.scss partial. [See here for more information](#bootstrap-override-values).


#### SCSS Variables
**How to use, and what to name them.**

Naming variables is a surprisingly contentious debate!  

For help with naming convention, use these resources:

* [Variable Naming The SASS way](http://thesassway.com/beginner/variable-naming)
* [Name Your Sass Variables Modularly](http://webdesign.tutsplus.com/articles/quick-tip-name-your-sass-variables-modularly--webdesign-13364)

General takeaways:

* Use semantic variable names that describe the functionality or purpose, when it makes sense to
* Use a pattern & stick to it - define your variable names to follow the same modular pattern

Examples of types of variables you may want to set in this file are:

##### Colors / theme variables

We suggest setting both color and theme variables in this file. Color variables simply reference a hexadecimal value, like `$white: #ffffff;`.

If you are writing a site that may use multiple color schemes, consider a theme approach. A theme approach doesn't reference variable color, but a usage reference variable that *then* references a usage of that color: `$primary-background: $white`.   You'd probably only want to take this approach if you're working on a heavily "themed" site that has multiple color schemes.

This can be further explored in another document. There is an ongoing debate about best practices here.

##### Grid / structure widths

Depending on your grid / structure setup, you may have consistent dimensions you'll constantly need to refer back to, or to use in mixins to determine grid column widths. Set these in one place so if the design layout changes for whatever reason, it's an easy fix.
```scss
$grid-column-width: 60px !default;
$grid-gutter-width: 20px !default;
$grid-columns: 12 !default;
```

##### Bootstrap override values
If you're using Bootstrap SASS you may want to override the out-of-the box variables that Bootstrap provides to you.  Some common examples below:

```scss
$container-lg: 1064px; // Bootstrap default is 1170px
$grid-gutter-width: 20px; // Bootstrap default is 30px
$font-size-base: 16px; // Bootstrap default is 14px
```

Note that you should load this _global.scss file *before* you load Bootstrap. The Bootstrap variables are declared with the `!default` flag, meaning variables declared *after* them will not apply.

From the SCSS documentation:

*You can assign to variables if they aren’t already assigned by adding the !default flag to the end of the value. This means that if the variable has already been assigned to, it won’t be re-assigned, but if it doesn’t have a value yet, it will be given one.*

Therefore, your import statements should look like this from your main.scss file:

```scss
@import 'base/variables' // includes bootstrap override variables
@import 'base/bootstrap' // this file imports bootstrap piecemeal or wholesale, your choice
```

##### Responsive breakpoints:
```scss
$breakpoint-small: 480px;

// usage:

@media (max-screen: $breakpoint-small) {
 // small stuff goes here
}

```

### Layouts Directory

Layout styles describe how the page sits on the page - the arrangement of elements on screen, but not necessarily their high-fidelity look. Consider layouts to be the "wire-framing" of the page, whereas component-level styles will determine their colors, background images, etc.  Grid-specific partials should live in here, as should any element level styles - such as the main navigation's structure. 

You may have a mixture of element level, ID level, and class level selectors in your layout partial(s), but rarely will these rules should nested.

### Pages Directory

The Pages directory contains page-specific styles (e.g, _contact-page.scss, _about.scss).  These could also be used as templates If designed and developed correctly, (e.g, _two-column-page.scss, _main-content-page.scss).  Preferably, these partials will be light, and most of the heavy-duty styles will be on the **component** level.

### Components Directory

Components are the individual widgets and modules that comprise your page. They should be considered standalone, reusable, and special thought should be considered as to whether the component could exist in multiple places within the site, or even on the same page.  Ideally, components should not be restricted by layout - a "sign up" widget that has a few form fields with a button and a line of text should be able to live as easily in the sidebar as it can in the header, and it will look different based on the context of the markup around it and the CSS that supports it.  Try to develop your component-level CSS in a way so a component could move to another part of the page without breaking.

Components should be *name-spaced* or *scoped* to apply additional styling to inner elements.  The recommended pattern is:
```scss
.my-widget {
	width: 50%;
	float: left;
	.my-widget-content-block {
		text-align: right;
	}
}
```

*In Markup:*

```html
<div class="my-widget">
  <div class="my-widget-content-block">
	  Content Goes Here
  </div>
</div>
```

Your top level component's style should apply to all of the components on the site, but you may need to add subclasses to your component to style it differently for the different places on the page it could exist.  A single component may exist in different templates or on different sections of the page, and therefore will require additional styles.  Your first inclination might be to use a parent selector to style it based on where it is on the page:

*Tempting...*
```scss
.my-widget {
  width: 50%;
  float: left; // default
    #sidebar & {
		width: 100%; // within the sidebar
		float: none;
	}
}
```

However, this is hinging on those styles always and only applying within an element with the ID sidebar.

A better approach would be to use a subclass within the component namespace:

*Better:*
```scss
.my-widget {
  width: 50%;
  float: left; // default
   &.my-widget-wide {
		width: 100%; // fits 100% of its container, regardless of where on the page
		float: none;
	}
}
```

Now, you can apply the `my-widget-wide` subclass and the subclasses will apply no matter where the element is in the markup:

```html
<div class="my-widget my-widget-wide">...</div>
```

### Utilities Directory

Store your mixins, functions, and [utility classes](#utility-classes) partials in the utilities directory.

#### Utility Classes

Utilities are one-off classes, often presentation-based, that can be used to set or override default styles.  Utility classes should have no more than 3 rules in them as a rule of thumb.  

A solid naming convention for your utility classes should be based on the rules being used:

```scss
.float-left {
	float: left;
}

.display-block {
	display: block;
}

.text-decoration-underline {
	text-decoration: underline;
}
```

This makes it easy to see from the markup alone what the utility class is supposed to do, and any developers in the future should never have to alter the class names or their rules.

Good uses of utility classes are:

* Clearfix classes
* Float classes
* Text formatting classes (text-decoration, justification, text style, etc)
* Positioning (absolute, relative, etc)
* Screen-Reader hidden text
* Text Replacement for hiding images
* Display / hide elements at specific breakpoints for responsive

Please note that frameworks such as Bootstrap and Foundation may have their own built-in utility classes; ensure you aren't duplicating their efforts before writing your own.

It may be tempting to take an approach that is overly dependent upon utility classes when writing markup:

Bad:

```html
<div class="my-component float-left">
  <h2 class="text-bold text-center">Headline</h2>
  <a href="#" class="text-no-underline text-all-caps">Call to Action</a>
</div>
```

This approach quickly results in your markup being littered with utility classes.  Generally speaking, before using the utility class, determine whether the style being applied is going to *always* be applied to this component / element. If so, consider rolling the declaration into the component style instead of depending on a utility class.

Good:

```html
<div class="my-component">
  <h2>Headline</h2>
  <a href="#">Call to Action</a>
</div>
```

In your _typography.scss partial, your default values would be set:

```css
h2 {
  font-weight: normal;
}
a {
  text-transform: uppercase;
}
```

In your _my-component.scss partial, any overrides or specific styles you need to spec for the component's inner markup are set.

```css
.my-component {
 float: left;
 h2 {
  font-weight: bold;
  text-align: center;
 }
 a { 
	 text-decoration: none;
 }
}
```