Section -3
- What is type annotation?
	- assign a type to a variable is call type annotation
- How to compile typescript?
	- `tsc variable.ts`
- What is type inference?
	- it is inferring for you
- What is any type?
	- we should not use it
- Where do we need to user `any` type annotation?
	- list of string array
	- where we need to give type annotation
- What is the type of the following "pickle" variable:
	- let pickle; (any)
- Why do we have to declare the type of function params?
	- because it will be `any` if it is not declared.



### Function Return

```tsx
type MyFuncReturn = ReturnType<typeof myFunc>
```

### Get Function Params Types:
```tsx
type MakeQueryParameters = Parameters<typeof makeQuery>
type MakeQueryParametersSecondsArgument = MakeQueryParameters[1]

```

### Get Function Promise Return type
```tsx
type ReturnValue = Awaited<ReturnType<typeof getUser>>
```


### Get Object Values
```tsx
// A standard JavaScript object
const COLORS = {
  primary: "#3490dc",
  secondary: "#ffed4a",
  danger: "#e3342f",
} as const; // ⚠️ Note: 'as const' is required here! (See explanation below)

// 1. Get the keys union first ("primary" | "secondary" | "danger")
type ColorKeys = keyof typeof COLORS;

// 2. Pass the keys back into the type to extract the values
type ColorValues = typeof COLORS[ColorKeys];
// Resulting Type: "#3490dc" | "#ffed4a" | "#e3342f"

// 💡 Or do it all in a single line:
type AllValues = typeof COLORS[keyof typeof COLORS];

```

### Extract from discriminated Union
```tsx
type Fruit = "apple" | "banana" | "orange";
type BananaAndOrange = Extract<Fruit, "banana" | "orange">; //type BananaAndOrange = "banana" | "orange"
```