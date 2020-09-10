## useEffect 
http://vuilaptrinh.com/2020-03-23-tat-tan-tat-huong-dan-ve-use-effect/#m%E1%BB%97i-l%E1%BA%A7n-render-l%C3%A0-m%E1%BB%99t-gi%C3%A1-tr%E1%BB%8B-prop-v%C3%A0-state-%C4%91%E1%BB%99c-l%E1%BA%ADp
- use went every thing change, update.
- can use to check "window" change side.
- carefull when working with function
***
## useMemo
http://vuilaptrinh.com/2019-06-17-huong-dan-toi-uu-hieu-nang-react-app/
### React.Memo 
- useMemo : không trả về 1 function, mà nó chỉ trả về kết quả(là cái return đó) của function.
- Là một Higher order component dùng để ghi nhớ kết quả của function component, tất nhiên nếu truyền cùng một prop thì kết quả trả về sẽ là không đổi, nên có thể lấy kết quả đã nhớ trước đó. 
### useMemo
- Tên có vẻ giống, nhưng không giống nhau, nếu React.memo là một HOC để ghi nhớ một function component, useMemo là hàm giống như helper cho phép chỉ định: lưu lại kết quả của hàm nào và những giá trị nào sẽ làm thay đổi kết quả đó.
- you want a slow function not recompute every single time when render component. (just use if value actually changed).
- don't use everywhere ,useMemo just use if that funct to slow and you don't want rerun that function.
- because useMemo use "memoized", to compare previouse value and additional value.
- const themeStyles = useMemo(() => { return {this is obj style} }, can't use to check themeStyles in this way.
- useEffect can't check "const themeStyles = {this is obj style}"(a variable). 
***
## useRef
http://vuilaptrinh.com/2019-06-22-su-dung-refs-trong-react/
- use for DOM element, working with input, take previous value and current value.
- Đừng xài ref nhiều quá
- Đừng bao giờ đụng vô string ref
- Dùng callback ref khi vấn đề tạo element động
- Nếu là class component, dùng createRef
- Là function component, dùng useRef
- Dùng forwardRef khi component cha cần truy cập đến component con

## useContext
http://vuilaptrinh.com/2018-05-16-huong-dan-react-context-api-ke-thay-the-redux/
- Với nhiều tầng component xếp chồng lên nhau, có thể sử dụng state, props, ... ở bất kì tầng nào, mà không cần truyền chúng xuống từ tầng, từng tầng 1.
- issue:
+ http://vuilaptrinh.com/2020-03-16-van-de-cua-react-context-tren-async/
+ http://vuilaptrinh.com/2020-03-08-huong-dan-su-dung-react-context-nhu-the-nao-cho-hieu-qua/

## useCallback:
- Gần giống useMemo nhưng nó trả về toàn bộ function, không phải chỉ mỗi kết quả (is return).
