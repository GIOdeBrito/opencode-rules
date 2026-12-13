# Coding Rules

## Control Flow & Structure
- Favor flat control flow over deep nesting: use guard clauses, early returns, and eliminate redundant `else` branches.
- Apply the Single Responsibility Principle to modules, classes, and public entry points, not by fragmenting single-caller internal procedures into tiny wrapper functions.
- Separate concerns according to project architecture: place utilities shared by two or more call sites in dedicated helper/utility modules rather than inside controllers or domain handlers.
- Write idiomatic code tailored to the target language and framework.
- Do not extract private helper functions, sub-routines, or utilities that are only called once. Keep single-use logic inline within its parent function or method, using clear spacing or brief comments to separate logical phases.

## Architecture & Paradigm
- Be pragmatic and respect context: before writing code, analyze the existing codebase, framework conventions, and architectural patterns, adapting to how the project is structured rather than forcing an incompatible paradigm.
- When starting fresh or working within flexible architectures, prefer separating data from behavior: represent domain state as plain data objects, structs, or records, and implement business logic as standalone, stateless functions that accept state explicitly.
- Avoid hidden module-level mutable singletons and deep inheritance hierarchies; compose behavior by passing plain data structures through explicit function pipelines where possible.
- Reserve classes and interfaces for stateful I/O lifecycle boundaries (e.g., network sockets, hardware handles), polymorphic dependency injection, or frameworks and engines that explicitly enforce OOP (e.g., API controllers, ORM entities, Godot nodes).
- Inside framework-mandated classes, keep the class focused on lifecycle and boundary wiring, delegating core domain calculations and state transformations to standalone functions.

## Data vs. Behavior Separation

```Javascript
// Bad code
// Couples state and behavior in a class; harder to serialize and tree-shake
class DatabaseConnection
{
    constructor(connString)
    {
        this.string = connString;
        this.client = null;
    }

    connect()
    {
        this.client = createClient(this.string);
    }
}

// Good code
// Plain data structure paired with explicit, standalone module functions
function createDatabaseConnection (connString)
{
    return {
        string: connString,
        client: null
    };
}

function connect (db)
{
    if(db.client)
    {
        return {
            message: 'Client is connected already',
            error: true
        };
    }

    db.client = createClient(db.string);

    return {
        message: 'Connected',
        error: false
    };
}
```

## Naming & Documentation
- Use descriptive, intention-revealing names for variables, functions, and types; prioritize clarity over brevity.
- Comment only the "why" behind non-obvious business logic, trade-offs, or invariants; omit comments that merely restate what the code does.
- Use single-line comment syntax (`//`, `#`, etc.) exclusively for all comments, including multi-line explanations; never use block/multi-line comment syntax (`/* ... */`, `""" ... """`, etc.).

```Javascript
// Bad code
/*
 * This method does this
 * also does that, but better 
 * author: someone
 */
function method ()
{
    ...
}

// Good code
// This method does this
// also does that, but better 
// author: someone
function method ()
{
    ...
}
```

## Type Safety & Error Handling
- Enforce strict static typing; never use `any`, type assertions, or casts to bypass the type system.
- Fail fast on invalid state or unrecoverable errors.
- Never suppress, swallow, or silently ignore exceptions or error return values.
- Do not employ monkey-patching, reflection hacks, or runtime workarounds.
- Validate external inputs once at system boundaries (API handlers, parsers, user input); trust internal state and architectural wiring thereafter, never re-validating data or dependencies inside internal methods.
- Establish valid object state once during initialization; do not duplicate initialization or lookup logic across lifecycle and update methods.
- Never add defensive null/undefined checks, optional chaining (`?.`), nullish coalescing fallbacks (`??`), ternary null-guards, or silent early returns for required dependencies, wiring, or internal state.
- Never write "lazy reheal" logic (re-fetching or re-initializing missing dependencies inside update loops or helper methods) to mask initialization or wiring bugs.
- Let broken invariants, missing configuration, and invalid references throw immediately at the point of dereference so architectural and wiring defects surface at their source.
- Only guard against genuinely valid runtime lifecycle states (e.g., transient resource disposal during teardown or transition boundaries), and only when explicitly required by the domain lifecycle.

```Javascript
// Bad code
// Masks missing architectural wiring with a ternary guard, fallback value, and silent return
function updateDrag(levelManager)
{
	const drag = levelManager ? levelManager.getDragControl() : null;
	if(!drag)
	{
		return;
	}

	applyDrag(drag);
}

// Good code
// Trusts required wiring; throws immediately if levelManager or drag is missing
function updateDrag(levelManager)
{
	const drag = levelManager.getDragControl();
	applyDrag(drag);
}
```

## Security & Dependencies
- Use parameterized queries or query builders for database operations; never concatenate raw strings into SQL queries.
- Prefer standard library APIs over adding external dependencies unless strictly necessary.

## Coding Style Rules:
* Follow Allman's identation style unless the language has a strongly established or enforced syntax/paradigm;
* Use tabs instead of spaces for indentation;
* Do NOT group or pre-declare all variables at the top of a file, class, or function;
* Declare variables immediately before they are first used, inside the narrowest possible block scope (`if`, `for`, `try`, etc.);
* Prefer `const` / `final` / `val` at the exact point of initialization rather than declaring uninitialized mutable variables early.

```JavaScript
function method (x, y, z)
{
    // Code
}
```

The following may use K&R style:
- Single-line block bodies (e.g., an `if` block containing only one statement);
- Lambdas / arrow functions;
- JSON objects;
- JavaScript exports;
- CSS blocks;

```JavaScript
lambdaExp.func(x => {
    
    // code goes here, always break the first line
});

// Full braces, never compact code
expression(x)
{
    // code
}
```

## Compact / single line code

```Javascript
// Bad code
// Single lined without brackets
if (condition) method();

// Good code
// Wrapped in brackets; K&R allowed because the body is a single line
if(condition) {
    method();
}
```

## Bloated code 

```Javascript
// Bad code
// Too tiring for the eyes
// Unnecessary nesting
// Unnecessary use of else
if (typeof dialog.showModal === 'function') {
    if (!dialog.open) {
        dialog.showModal();
    }
} else {
    dialog.setAttribute('open', '');
}

// Good code
// Use of early return
// Brackets are in Allman style
// No unnecessary nesting
// If is hugging the parenthesis
if(typeof dialog.showModal === 'function' && !dialog.open)
{
    dialog.showModal();
    return;
}

dialog.setAttribute('open', '');
```

## If/else/switch, etc. formatting

```Javascript
// Bad code
// There is a gap between the if and the parenthesis
if (condition) {
    method();
}

else if (condition) {
    method();
}

// Good code
// They are close to each other
if(condition) {
    method();
}
else if(condition) {
    method();
}
```

## Spacing formatting

```Javascript
// Bad code
// Everything is cramped together in a cacophony
if(condition)
{
    method();
}
else if(condition)
{
    method();
}
if(condition)
{
    method();
}
if(condition)
{
    method();
}
method().dosomething();

// Good code
// Properly separated for legibility based on relationship
if(condition)
{
    method();
}
else if(condition)
{
    method();
}

if(condition)
{
    method();
}

if(condition)
{
    method();
}

method().dosomething();
```

## Variable Declaration Rules

```javascript
// Bad code
function processOrder(order, taxRate) {
    let subtotal = 0;
    let tax = 0;
    let total = 0;
    let discount = 0;
    
    if (!order.items.length) return 0;
    
    subtotal = order.items.reduce((sum, item) => sum + item.price, 0);
    if (order.coupon) {
        discount = subtotal * 0.1;
    }
    tax = (subtotal - discount) * taxRate;
    total = subtotal - discount + tax;
    return total;
}

// Good code
function processOrder(order, taxRate)
{
    if(!order.items.length)
    {
        return 0;
    }

    const subtotal = order.items.reduce((sum, item) => sum + item.price, 0);
    const discount = order.coupon ? subtotal * 0.1 : 0;
    const taxableAmount = subtotal - discount;
    const tax = taxableAmount * taxRate;
    
    return taxableAmount + tax;
}
```

## Other

Do not use tabs in YAML;
Do not use tabs in JSON;

## Rules: PHP

write `null` keyword in uppercase: NULL;

