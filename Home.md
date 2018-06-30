# Rpure::Sass

Sass framework [Pure.CSS](https://purecss.io/) based and ready to use in Ruby projects.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'rpure-sass', :git => 'https://github.com/efremropelato/rpure-sass/rpure-sass.git'
```

## Grids

Let's start with a simple example. Here's a grid with three columns:

```html
<div class="rpure-g">
    <div class="rpure-u-1-3"><p>Thirds</p></div>
    <div class="rpure-u-1-3"><p>Thirds</p></div>
    <div class="rpure-u-1-3"><p>Thirds</p></div>
</div>
```

### Grids Units Sizes

Rpure ships with both a **5ths** and **24ths** based grid. Depicted below are the available units that can be appended to the **rpure-u-\*** classname where `*` is one of the unit fractions listed below. For example the unit classname for 50% width is: `rpure-u-1-2`.

### An Example of Rpure Responsive Grids

The example below leverages Rpure's Responsive Grid to create a row with four columns. The columns stack on small screens, take up `width: 50%` on medium-sized screens, and `width: 25%` on large screens.

This is done by adding the `.rpure-u-1` class for small screens, `.rpure-u-md-1-2` for medium-sized screens, and `.rpure-u-lg-1-4` for large screens. *Resize the page to see the grid respond to the screen size.*

## Forms

To create a default inline form, add the`rpure-form` classname to any `<form>`element.

```html
<form class="rpure-form">
    <fieldset>
        <legend>A compact inline form</legend>
        <input type="email" placeholder="Email">
        <input type="password" placeholder="Password">
        <label for="remember">
            <input id="remember" type="checkbox"> Remember me
        </label>
        <button type="submit" class="rpure-button rpure-button-primary">Sign in</button>
    </fieldset>
</form>
```

### Stacked Form

To create a stacked form with input elements below the labels, add the `rpure-form-stacked` classname to a `<form>` element alongside `rpure-form`.

```html
<form class="rpure-form rpure-form-stacked">
    <fieldset>
        <legend>A Stacked Form</legend>
        <label for="email">Email</label>
        <input id="email" type="email" placeholder="Email">
        <span class="rpure-form-message">This is a required field.</span>
        <label for="password">Password</label>
        <input id="password" type="password" placeholder="Password">
        <label for="state">State</label>
        <select id="state">
            <option>AL</option>
            <option>CA</option>
            <option>IL</option>
        </select>
        <label for="remember" class="rpure-checkbox">
            <input id="remember" type="checkbox"> Remember me
        </label>
        <button type="submit" class="rpure-button rpure-button-primary">Sign in</button>
    </fieldset>
</form>
```

### Aligned Form

To create an aligned form, add the `rpure-form-aligned` classname to a `<form>`element alongside `rpure-form`. In an aligned form, the labels are right-aligned against the form input controls, but on smaller screens revert to a stacked form.

```html
<form class="rpure-form rpure-form-aligned">
    <fieldset>
        <div class="rpure-control-group">
            <label for="name">Username</label>
            <input id="name" type="text" placeholder="Username">
            <span class="rpure-form-message-inline">This is a required field.</span>
        </div>
        <div class="rpure-control-group">
            <label for="password">Password</label>
            <input id="password" type="password" placeholder="Password">
        </div>
        <div class="rpure-control-group">
            <label for="email">Email Address</label>
            <input id="email" type="email" placeholder="Email Address">
        </div>
        <div class="rpure-control-group">
            <label for="foo">Supercalifragilistic Label</label>
            <input id="foo" type="text" placeholder="Enter something here...">
        </div>
        <div class="rpure-controls">
            <label for="cb" class="rpure-checkbox">
                <input id="cb" type="checkbox"> I've read the terms and conditions
            </label>
            <button type="submit" class="rpure-button rpure-button-primary">Submit</button>
        </div>
    </fieldset>
</form>
```

### Multi-Column Form (with Rpure Grids)

To create multi-column forms, include your form elements within a Rpure Grid. Creating responsive multi-column forms (like the example below) requires Rpure Responsive Grids to be present on the page.

```html
<form class="rpure-form rpure-form-stacked">
    <fieldset>
        <legend>Legend</legend>
        <div class="rpure-g">
            <div class="rpure-u-1 rpure-u-md-1-3">
                <label for="first-name">First Name</label>
                <input id="first-name" class="rpure-u-23-24" type="text">
            </div>
            <div class="rpure-u-1 rpure-u-md-1-3">
                <label for="last-name">Last Name</label>
                <input id="last-name" class="rpure-u-23-24" type="text">
            </div>
            <div class="rpure-u-1 rpure-u-md-1-3">
                <label for="email">E-Mail</label>
                <input id="email" class="rpure-u-23-24" type="email" required>
            </div>
            <div class="rpure-u-1 rpure-u-md-1-3">
                <label for="city">City</label>
                <input id="city" class="rpure-u-23-24" type="text">
            </div>
            <div class="rpure-u-1 rpure-u-md-1-3">
                <label for="state">State</label>
                <select id="state" class="rpure-input-1-2">
                    <option>AL</option>
                    <option>CA</option>
                    <option>IL</option>
                </select>
            </div>
        </div>
        <label for="terms" class="rpure-checkbox">
            <input id="terms" type="checkbox"> I've read the terms and conditions
        </label>
        <button type="submit" class="rpure-button rpure-button-primary">Submit</button>
    </fieldset>
</form>
```

### Grouped Inputs

To group sets of text-based input elements, wrap them in a `<fieldset>` element with a `rpure-group` classname. Grouped inputs work well for sign-up forms and look natural on mobile devices.

```html
<form class="rpure-form">
    <fieldset class="rpure-group">
        <input type="text" class="rpure-input-1-2" placeholder="Username">
        <input type="text" class="rpure-input-1-2" placeholder="Password">
        <input type="email" class="rpure-input-1-2" placeholder="Email">
    </fieldset>
    <fieldset class="rpure-group">
        <input type="text" class="rpure-input-1-2" placeholder="A title">
        <textarea class="rpure-input-1-2" placeholder="Textareas work too"></textarea>
    </fieldset>
    <button type="submit" class="rpure-button rpure-input-1-2 rpure-button-primary">Sign in</button>
</form>
```

### Input Sizing

Input elements have fluid width sizes in a syntax that is similar to Rpure Grids. You can apply a `rpure-input-*` class to these elements.

```html
<form class="rpure-form">
    <input class="rpure-input-1" type="text" placeholder=".rpure-input-1"><br>
    <input class="rpure-input-2-3" type="text" placeholder=".rpure-input-2-3"><br>
    <input class="rpure-input-1-2" type="text" placeholder=".rpure-input-1-2"><br>
    <input class="rpure-input-1-3" type="text" placeholder=".rpure-input-1-3"><br>
    <input class="rpure-input-1-4" type="text" placeholder=".rpure-input-1-4"><br>
 </form>
```

You can control input sizing even further by wrapping them in grid containers. In the example below, the `<input>` elements have a `rpure-input-1` class, but are wrapped in a `<div>` with a specific grid class.

```html
<form class="rpure-form rpure-g">
    <div class="rpure-u-1-4">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-1-4">
    </div>
    <div class="rpure-u-3-4">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-3-4">
    </div>
    <div class="rpure-u-1-2">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-1-2">
    </div>
    <div class="rpure-u-1-2">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-1-2">
    </div>
    <div class="rpure-u-1-8">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-1-8">
    </div>
    <div class="rpure-u-1-8">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-1-8">
    </div>
    <div class="rpure-u-1-4">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-1-4">
    </div>
    <div class="rpure-u-1-2">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-1-2">
    </div>
    <div class="rpure-u-1-5">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-1-5">
    </div>
    <div class="rpure-u-2-5">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-2-5">
    </div>
    <div class="rpure-u-2-5">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-2-5">
    </div>
    <div class="rpure-u-1">
        <input class="rpure-input-1" type="text" placeholder=".rpure-u-1">
    </div>
</form>
```

### Required Inputs

To mark a form control as required, add the `required` attribute.

```html
<form class="rpure-form">
    <input type="email" placeholder="Requires an email" required>
</form>
```

### Disabled Inputs

To disable a form control, add the `disabled` attribute.

```html
<form class="rpure-form">
    <input type="text" placeholder="Disabled input here..." disabled>
</form>
```

### Read-Only Inputs

To make a form input read-only, add the `readonly` attribute. The difference between `disabled` and `readonly` is read-only inputs are still focusable. This allows people to interact with the input and select its text, whereas disabled controls are not interactive.

```html
<form class="rpure-form">
    <input type="text" value="Readonly input here..." readonly>
</form>
```

### Rounded Inputs

To display a form control with rounded corners, add the `rpure-input-rounded`classname.

```html
<form class="rpure-form">
    <input type="text" class="rpure-input-rounded">
    <button type="submit" class="rpure-button">Search</button>
</form>
```

### Checkboxes and Radios

To normalize and align checkboxes and radio inputs, add the `rpure-checkbox` or `rpure-radio` classname.

```html
<form class="rpure-form">
    <label for="option-one" class="rpure-checkbox">
        <input id="option-one" type="checkbox" value="">
        Here's option one.
    </label>
    <label for="option-two" class="rpure-radio">
        <input id="option-two" type="radio" name="optionsRadios" value="option1" checked>
        Here's a radio button. You can choose this one..
    </label>
    <label for="option-three" class="rpure-radio">
        <input id="option-three" type="radio" name="optionsRadios" value="option2">
        ..Or this one!
    </label>
</form>
```

## Buttons

### Default Buttons

To create a Rpure Button, add the `rpure-button` classname to any `<a>` or `<button>`element.

```html
<a class="rpure-button" href="#">A Rpure Button</a>
<button class="rpure-button">A Rpure Button</button>
```

### Disabled Buttons

To mark a button as disabled, add the `rpure-button-disabled` classname alongside `rpure-button`. Alternatively, add the "disabled" attribute directly to your button.

```html
<button class="rpure-button rpure-button-disabled">A Disabled Button</button>
<button class="rpure-button" disabled>A Disabled Button</button>
```

### Active Buttons

To style a button so that it appears "pressed", add the `rpure-button-active`classname alongside `rpure-button`.

```html
<a class="rpure-button rpure-button-active" href="#">An Active Button</a>
<button class="rpure-button rpure-button-active">An Active Button</button>
```

### Primary Buttons

To indicate that a button represents a primary action, add the `rpure-button-primary`classname alongside `rpure-button`.

```html
<a class="rpure-button rpure-button-primary" href="#">A Primary Button</a>
<button class="rpure-button rpure-button-primary">A Primary Button</button>
```

### Other Buttons

```html
<div>
    <button class="rpure-button-success rpure-button">Success Button</button>
    <button class="rpure-button-error rpure-button">Error Button</button>
    <button class="rpure-button-warning rpure-button">Warning Button</button>
    <button class="rpure-button-secondary rpure-button">Secondary Button</button>
</div>
```

### Buttons with different sizes

```html
<div>
    <button class="rpure-button-xsmall rpure-button">Extra Small Button</button>
    <button class="rpure-button-small rpure-button">Small Button</button>
    <button class="rpure-button">Regular Button</button>
    <button class="rpure-button-large rpure-button">Large Button</button>
    <button class="rpure-button-xlarge rpure-button">Extra Large Button</button>
</div>
```

### Buttons with icons

Rpure doesn't ship with icon fonts, but we play nice with existing ones. Incorporating icon fonts with Rpure Buttons is easy. In the example below, we're using icon fonts from [Font Awesome](http://fortawesome.github.io/Font-Awesome/). Put the [Font Awesome CSS file](http://fortawesome.github.io/Font-Awesome/get-started/) on your page and use an `<i>`element within a `rpure-button` element.

```html
<button class="rpure-button">
    <i class="fa fa-cog"></i>
    Settings
</button>
<a class="rpure-button" href="#">
    <i class="fa fa-shopping-cart fa-lg"></i>
    Checkout
</a>
```

### Button Groups

Group multiple buttons together on a single line.

```html
<div class="rpure-button-group" role="group" aria-label="...">
    <button class="rpure-button">A Rpure Button</button>
    <button class="rpure-button">A Rpure Button</button>
    <button class="rpure-button rpure-button-active">A Rpure Button</button>
</div>
```

## Tables

### Default Table

To style an HTML table, add the `rpure-table` classname. This class adds padding and borders to table elements, and emphasizes the header.

```html
<table class="rpure-table">
    <thead>
        <tr>
            <th>#</th>
            <th>Make</th>
            <th>Model</th>
            <th>Year</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>Honda</td>
            <td>Accord</td>
            <td>2009</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Toyota</td>
            <td>Camry</td>
            <td>2012</td>
        </tr>
        <tr>
            <td>3</td>
            <td>Hyundai</td>
            <td>Elantra</td>
            <td>2010</td>
        </tr>
    </tbody>
</table>
```

### Bordered Table

To add horizontal and vertical borders to all cells, add the `rpure-table-bordered`classname to the `<table>` element.

```html
<table class="rpure-table rpure-table-bordered">
    <thead>
....
```

### Table with Horizontal Borders

If you prefer horizontal lines only, add the `rpure-table-horizontal` classname to the `<table>` element.

```html
<table class="rpure-table rpure-table-horizontal">
    <thead>
....
```

### Striped Table

Large tables are easier to parse visually if rows are easily distinguishable. Adding the `rpure-table-odd` class name to every other `<tr>` element changes the background of the row and creates a zebra-styled effect.

**Note:** *In browsers which support the CSS3 [`nth-child` pseudo selector](http://caniuse.com/#search=nth-child) a simpler approach can be used. The `rpure-table-striped` classname can be added to the `<table>` element and the zebra-styled striping will happen automatically. This approach will *not* work in Internet Explorer 8 or lower.*

```html
<table class="rpure-table">
    <thead>
....
    <tbody>
        <tr class="rpure-table-odd">
            <td>1</td>
            <td>Honda</td>
            <td>Accord</td>
            <td>2009</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Toyota</td>
            <td>Camry</td>
            <td>2012</td>
        </tr>
....
```

## Menus

### Vertical Menu

### Horizontal Menu

### Selected and Disabled Items

### Dropdowns

### Vertical Menu with Submenus

### Scrollable Horizontal Menu

### Scrollable Vertical Menu

### Responsive Menus That Hide