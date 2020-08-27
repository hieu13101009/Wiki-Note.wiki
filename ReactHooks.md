## useEffect 
- use went every thing change, update.
- can use to check "window" change side.
## useMemo
- you want a slow function not recompute every single time when render component. (just use if value actually changed).
- don't use everywhere ,useMemo just use if that funct to slow and you don't want rerun that function.
- because useMemo use "memoized", to compare previouse value and additional value.
- const themeStyles = useMemo(() => { return {this is obj style} }, can't use to check themeStyles in this way.
- useEffect can't check "const themeStyles = {this is obj style}"(a variable). 
