```tsx
function useState(initialValue){
	let state = initialValue
	function setState(newUpdate){
		state = newUpdate
	}
	return [state, setState]
}
```

#### From UI to React Architecture:
1. Design
2. Break into Components
3. Identify Data
4. Identify State
5. Decide State Ownership
6. Pass Props
7. Build Components
8. Connect Interactions



Deriving State Anti-pattern

Why is using useEffect to calculate state considered an anti-pattern?
- It causes an unnecessary extra render cycle because React must first render with the old state, then useEffect runs and updates state again, triggering an second render.
- The derived value can simply be calculated directly during render from the source of truth, eliminating the unnecessary useEffect and second render.

What is the recommended alternative to calculating state in useEffect?
- calculate states directly in render using the source of truth.


UseState & Redundant State Anti-Pattern

What is the recommended approach when working with values that do not need to trigger a re-render in react?
- useRef such as timer id

What is the problem with storing the entire selected object in state, such as a selected hotel?
- Storing the entire object can lead to redunandt data and potentially stale information





