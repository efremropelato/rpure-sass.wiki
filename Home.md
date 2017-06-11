# Makepure::Sass

Sass framework [Pure.CSS](https://purecss.io/) based and ready to use in Ruby projects.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'makepure-sass', :git => 'https://github.com/MakeplanSAS/makepure-sass.git'
```

## Grids

Let's start with a simple example. Here's a grid with three columns:

```html
<div class="make-g">
    <div class="make-u-1-3"><p>Thirds</p></div>
    <div class="make-u-1-3"><p>Thirds</p></div>
    <div class="make-u-1-3"><p>Thirds</p></div>
</div>
```

### Grids Units Sizes

Makepure ships with both a **5ths** and **24ths** based grid. Depicted below are the available units that can be appended to the **make-u-\*** classname where `*` is one of the unit fractions listed below. For example the unit classname for 50% width is: `make-u-1-2`.

### An Example of Makepure Responsive Grids

The example below leverages Makepure's Responsive Grid to create a row with four columns. The columns stack on small screens, take up `width: 50%` on medium-sized screens, and `width: 25%` on large screens.

This is done by adding the `.make-u-1` class for small screens, `.make-u-md-1-2` for medium-sized screens, and `.make-u-lg-1-4` for large screens. *Resize the page to see the grid respond to the screen size.*

## Forms

To create a default inline form, add the`make-form` classname to any `<form>`element.

```html
<form class="make-form">
    <fieldset>
        <legend>A compact inline form</legend>
        <input type="email" placeholder="Email">
        <input type="password" placeholder="Password">
        <label for="remember">
            <input id="remember" type="checkbox"> Remember me
        </label>
        <button type="submit" class="make-button make-button-primary">Sign in</button>
    </fieldset>
</form>
```

### Stacked Form

To create a stacked form with input elements below the labels, add the `make-form-stacked` classname to a `<form>` element alongside `make-form`.

```html
<form class="make-form make-form-stacked">
    <fieldset>
        <legend>A Stacked Form</legend>
        <label for="email">Email</label>
        <input id="email" type="email" placeholder="Email">
        <span class="make-form-message">This is a required field.</span>
        <label for="password">Password</label>
        <input id="password" type="password" placeholder="Password">
        <label for="state">State</label>
        <select id="state">
            <option>AL</option>
            <option>CA</option>
            <option>IL</option>
        </select>
        <label for="remember" class="make-checkbox">
            <input id="remember" type="checkbox"> Remember me
        </label>
        <button type="submit" class="make-button make-button-primary">Sign in</button>
    </fieldset>
</form>
```

### Aligned Form

To create an aligned form, add the `make-form-aligned` classname to a `<form>`element alongside `make-form`. In an aligned form, the labels are right-aligned against the form input controls, but on smaller screens revert to a stacked form.

```html
<form class="make-form make-form-aligned">
    <fieldset>
        <div class="make-control-group">
            <label for="name">Username</label>
            <input id="name" type="text" placeholder="Username">
            <span class="make-form-message-inline">This is a required field.</span>
        </div>
        <div class="make-control-group">
            <label for="password">Password</label>
            <input id="password" type="password" placeholder="Password">
        </div>
        <div class="make-control-group">
            <label for="email">Email Address</label>
            <input id="email" type="email" placeholder="Email Address">
        </div>
        <div class="make-control-group">
            <label for="foo">Supercalifragilistic Label</label>
            <input id="foo" type="text" placeholder="Enter something here...">
        </div>
        <div class="make-controls">
            <label for="cb" class="make-checkbox">
                <input id="cb" type="checkbox"> I've read the terms and conditions
            </label>
            <button type="submit" class="make-button make-button-primary">Submit</button>
        </div>
    </fieldset>
</form>
```

### Multi-Column Form (with Makepure Grids)

To create multi-column forms, include your form elements within a Makepure Grid. Creating responsive multi-column forms (like the example below) requires Makepure Responsive Grids to be present on the page.

```html
<form class="make-form make-form-stacked">
    <fieldset>
        <legend>Legend</legend>
        <div class="make-g">
            <div class="make-u-1 make-u-md-1-3">
                <label for="first-name">First Name</label>
                <input id="first-name" class="make-u-23-24" type="text">
            </div>
            <div class="make-u-1 make-u-md-1-3">
                <label for="last-name">Last Name</label>
                <input id="last-name" class="make-u-23-24" type="text">
            </div>
            <div class="make-u-1 make-u-md-1-3">
                <label for="email">E-Mail</label>
                <input id="email" class="make-u-23-24" type="email" required>
            </div>
            <div class="make-u-1 make-u-md-1-3">
                <label for="city">City</label>
                <input id="city" class="make-u-23-24" type="text">
            </div>
            <div class="make-u-1 make-u-md-1-3">
                <label for="state">State</label>
                <select id="state" class="make-input-1-2">
                    <option>AL</option>
                    <option>CA</option>
                    <option>IL</option>
                </select>
            </div>
        </div>
        <label for="terms" class="make-checkbox">
            <input id="terms" type="checkbox"> I've read the terms and conditions
        </label>
        <button type="submit" class="make-button make-button-primary">Submit</button>
    </fieldset>
</form>
```

### Grouped Inputs

To group sets of text-based input elements, wrap them in a `<fieldset>` element with a `make-group` classname. Grouped inputs work well for sign-up forms and look natural on mobile devices.

```html
<form class="make-form">
    <fieldset class="make-group">
        <input type="text" class="make-input-1-2" placeholder="Username">
        <input type="text" class="make-input-1-2" placeholder="Password">
        <input type="email" class="make-input-1-2" placeholder="Email">
    </fieldset>
    <fieldset class="make-group">
        <input type="text" class="make-input-1-2" placeholder="A title">
        <textarea class="make-input-1-2" placeholder="Textareas work too"></textarea>
    </fieldset>
    <button type="submit" class="make-button make-input-1-2 make-button-primary">Sign in</button>
</form>
```

### Input Sizing

Input elements have fluid width sizes in a syntax that is similar to Makepure Grids. You can apply a `make-input-*` class to these elements.

```html
<form class="make-form">
    <input class="make-input-1" type="text" placeholder=".make-input-1"><br>
    <input class="make-input-2-3" type="text" placeholder=".make-input-2-3"><br>
    <input class="make-input-1-2" type="text" placeholder=".make-input-1-2"><br>
    <input class="make-input-1-3" type="text" placeholder=".make-input-1-3"><br>
    <input class="make-input-1-4" type="text" placeholder=".make-input-1-4"><br>
 </form>
```

You can control input sizing even further by wrapping them in grid containers. In the example below, the `<input>` elements have a `make-input-1` class, but are wrapped in a `<div>` with a specific grid class.

```html
<form class="make-form make-g">
    <div class="make-u-1-4">
        <input class="make-input-1" type="text" placeholder=".make-u-1-4">
    </div>
    <div class="make-u-3-4">
        <input class="make-input-1" type="text" placeholder=".make-u-3-4">
    </div>
    <div class="make-u-1-2">
        <input class="make-input-1" type="text" placeholder=".make-u-1-2">
    </div>
    <div class="make-u-1-2">
        <input class="make-input-1" type="text" placeholder=".make-u-1-2">
    </div>
    <div class="make-u-1-8">
        <input class="make-input-1" type="text" placeholder=".make-u-1-8">
    </div>
    <div class="make-u-1-8">
        <input class="make-input-1" type="text" placeholder=".make-u-1-8">
    </div>
    <div class="make-u-1-4">
        <input class="make-input-1" type="text" placeholder=".make-u-1-4">
    </div>
    <div class="make-u-1-2">
        <input class="make-input-1" type="text" placeholder=".make-u-1-2">
    </div>
    <div class="make-u-1-5">
        <input class="make-input-1" type="text" placeholder=".make-u-1-5">
    </div>
    <div class="make-u-2-5">
        <input class="make-input-1" type="text" placeholder=".make-u-2-5">
    </div>
    <div class="make-u-2-5">
        <input class="make-input-1" type="text" placeholder=".make-u-2-5">
    </div>
    <div class="make-u-1">
        <input class="make-input-1" type="text" placeholder=".make-u-1">
    </div>
</form>
```

### Required Inputs

To mark a form control as required, add the `required` attribute.

```html
<form class="make-form">
    <input type="email" placeholder="Requires an email" required>
</form>
```

### Disabled Inputs

To disable a form control, add the `disabled` attribute.

```html
<form class="make-form">
    <input type="text" placeholder="Disabled input here..." disabled>
</form>
```

### Read-Only Inputs

To make a form input read-only, add the `readonly` attribute. The difference between `disabled` and `readonly` is read-only inputs are still focusable. This allows people to interact with the input and select its text, whereas disabled controls are not interactive.

```html
<form class="make-form">
    <input type="text" value="Readonly input here..." readonly>
</form>
```

### Rounded Inputs

To display a form control with rounded corners, add the `make-input-rounded`classname.

```html
<form class="make-form">
    <input type="text" class="make-input-rounded">
    <button type="submit" class="make-button">Search</button>
</form>
```

### Checkboxes and Radios

To normalize and align checkboxes and radio inputs, add the `make-checkbox` or `make-radio` classname.

```html
<form class="make-form">
    <label for="option-one" class="make-checkbox">
        <input id="option-one" type="checkbox" value="">
        Here's option one.
    </label>
    <label for="option-two" class="make-radio">
        <input id="option-two" type="radio" name="optionsRadios" value="option1" checked>
        Here's a radio button. You can choose this one..
    </label>
    <label for="option-three" class="make-radio">
        <input id="option-three" type="radio" name="optionsRadios" value="option2">
        ..Or this one!
    </label>
</form>
```

## Buttons

### Default Buttons

To create a Makepure Button, add the `make-button` classname to any `<a>` or `<button>`element.

```html
<a class="make-button" href="#">A Makepure Button</a>
<button class="make-button">A Makepure Button</button>
```

### Disabled Buttons

To mark a button as disabled, add the `make-button-disabled` classname alongside `make-button`. Alternatively, add the "disabled" attribute directly to your button.

```html
<button class="make-button make-button-disabled">A Disabled Button</button>
<button class="make-button" disabled>A Disabled Button</button>
```

### Active Buttons

To style a button so that it appears "pressed", add the `make-button-active`classname alongside `make-button`.

```html
<a class="make-button make-button-active" href="#">An Active Button</a>
<button class="make-button make-button-active">An Active Button</button>
```

### Primary Buttons

To indicate that a button represents a primary action, add the `make-button-primary`classname alongside `make-button`.

```html
<a class="make-button make-button-primary" href="#">A Primary Button</a>
<button class="make-button make-button-primary">A Primary Button</button>
```

### Other Buttons

```html
<div>
    <button class="make-button-success make-button">Success Button</button>
    <button class="make-button-error make-button">Error Button</button>
    <button class="make-button-warning make-button">Warning Button</button>
    <button class="make-button-secondary make-button">Secondary Button</button>
</div>
```

### Buttons with different sizes

```html
<div>
    <button class="make-button-xsmall make-button">Extra Small Button</button>
    <button class="make-button-small make-button">Small Button</button>
    <button class="make-button">Regular Button</button>
    <button class="make-button-large make-button">Large Button</button>
    <button class="make-button-xlarge make-button">Extra Large Button</button>
</div>
```

### Buttons with icons

Makepure doesn't ship with icon fonts, but we play nice with existing ones. Incorporating icon fonts with Makepure Buttons is easy. In the example below, we're using icon fonts from [Font Awesome](http://fortawesome.github.io/Font-Awesome/). Put the [Font Awesome CSS file](http://fortawesome.github.io/Font-Awesome/get-started/) on your page and use an `<i>`element within a `make-button` element.

```html
<button class="make-button">
    <i class="fa fa-cog"></i>
    Settings
</button>
<a class="make-button" href="#">
    <i class="fa fa-shopping-cart fa-lg"></i>
    Checkout
</a>
```

### Button Groups

Group multiple buttons together on a single line.

```html
<div class="make-button-group" role="group" aria-label="...">
    <button class="make-button">A Makepure Button</button>
    <button class="make-button">A Makepure Button</button>
    <button class="make-button make-button-active">A Makepure Button</button>
</div>
```

## Tables

### Default Table

To style an HTML table, add the `make-table` classname. This class adds padding and borders to table elements, and emphasizes the header.

```html
<table class="make-table">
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

To add horizontal and vertical borders to all cells, add the `make-table-bordered`classname to the `<table>` element.

```html
<table class="make-table make-table-bordered">
    <thead>
....
```

### Table with Horizontal Borders

If you prefer horizontal lines only, add the `make-table-horizontal` classname to the `<table>` element.

```html
<table class="make-table make-table-horizontal">
    <thead>
....
```

### Striped Table

Large tables are easier to parse visually if rows are easily distinguishable. Adding the `make-table-odd` class name to every other `<tr>` element changes the background of the row and creates a zebra-styled effect.

**Note:** *In browsers which support the CSS3 [`nth-child` pseudo selector](http://caniuse.com/#search=nth-child) a simpler approach can be used. The `make-table-striped` classname can be added to the `<table>` element and the zebra-styled striping will happen automatically. This approach will *not* work in Internet Explorer 8 or lower.*

```html
<table class="make-table">
    <thead>
....
    <tbody>
        <tr class="make-table-odd">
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