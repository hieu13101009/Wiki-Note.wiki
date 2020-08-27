## useEffect 
- use went every thing change, update.
- can use to check "window" change side.
## useMemo
- you want a slow function not recompute every single time when render component. (just use if value actually changed).
- don't use everywhere ,useMemo just use if that funct to slow and you don't want rerun that function.
- because useMemo use "memoized", to compare previouse value and additional value.
- const themeStyles = useMemo(() => { return {this is obj style} }, can't use to check themeStyles in this way.
- useEffect can't check "const themeStyles = {this is obj style}"(a variable). 
## useRef
- use for DOM element, working with input, take previous value and current value.
`
- Đừng xài ref nhiều quá
- Đừng bao giờ đụng vô string ref
- Dùng callback ref khi anh em đụng đến vấn đề tạo element động
- Nếu là class component, dùng createRef an toàn nhất
- Là function component, dùng useRef cho hợp xu thế
- Dùng forwardRef khi component cha cần truy cập đến component con
`