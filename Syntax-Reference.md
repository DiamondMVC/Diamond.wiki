Here is a complete list of the current syntax as of 2.0.0

## Code Block

```
@{
	// Any piece of D code will fit here
	// You can declare functions, classes, variables etc.
}
```

### Example

```
@{
	auto getFoo()
	{
		return "bar";
	}
}
```

## Escaping Text

```
@(Text or symbols to escape, this can even be D code or Diamond expressions)
```

### Example

```
@(<span>The tags are escaped</span>)
```

## Escaping Variables/Expressions

```
@$=variable_to_escape;
@$=(expression_to_escape);
```

### Example

```
@:auto foo = "<span>Bar</span>";
@$=foo;
```

## Unescaped Variable/Expression

```
@=variable_to_not_escape;
@=(expression_to_not_escape);
```

### Example

```
@:auto foo = "<span>Bar</span>";
@=foo;
```

## Linear expressions

```
@:linear_code

@:linear_code {
	Html or Diamond expressions here
}

// Linear code will work with nested {}, [] or ()
```

### Example

```
@:foreach (person; persons) {
	<span>Person: @=person.name;</span>
}
```

## Comments

```
@* Comment here *

@*
	Comment here
*
```

Alternative using linear expressions

```
@:// Comment here
```

### Example

```
@*
   Hello World!
*
```

## Metadata Block

```
@[
	// Metadata here
]
```

### Example

```
@[
    layout:
        layout
---
    route:
        home
]
```

## Placeholders

```
@<placeholder_here>
```

### Example

```
@<title>
```

## Sections

```
@!sectionName:

// This will create a default section
@!:
```

### Example

view1:
```
@!phone:
<div class="phone">
    <p>Hello Phone!</p>
</div>

@!desktop:
<div class="desktop">
    <p>Hello Desktop!</p>
</div>
```

view2:
```
@:render("view1", "phone"); // Will render view1 with the phone section
@:render("view1", "desktop"); // Will render view1 with the desktop section
```
