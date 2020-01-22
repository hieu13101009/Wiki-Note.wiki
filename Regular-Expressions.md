```
- Search pattein

meta-character: 

\d\d\d-\d\d\d-\d\d\d : 123-354-232.




- Single char: 
	\d -> 0-9
	\w -> A-Za-z0-9
	\s -> whitespace(space, tab)
	. -> any character whatever
	
	\d\w\d\w chữ xen số 1a2b

	\s\s 2 khoảng trắng


- Quatifiers:

	* -> 0 or more
	+ -> 1 or more
	? -> 0 or 1
	{ min, max }
	{ n }

	\w{5} tìm từ 5 chữ cái trong câu.
	\s\w{5}\s : khoảng trắng 5 chữ cái, khoảng trắng
	\w\d+

	colou?rs?


- Position:

	^ - begining of line
	$ - end
	\b - word boundary

	\w+ : tìm toàn bộ từ
	^\w+ : đầu dòng, tìm 1 hay nhiều char (nó ra từ đầu tiên)
	^\w+$ : tìm trong string có 1 từ duy nhất.
	\w+$ : thế này mới tìm được từ cuối trong string dài, hoặc 1 string có 1 từ duy nhất.

	\b\w{4}\b : chữ và ranh giới 2 bên(tính cả kí tự khác miễn là cách ngăn:  "555t.1234" ở đây nói đến dấu chấm ".")

--------------------------------------------------------------------------------------------------------------------------------------------


- Char-class:

	chơi với ->	[]
	
	[abc]
	[-.] :  .net hoặc .com hoặc .org
	\. : tìm chấm nhỏ
	l[yi]nk : match lynk hoặc link
	l[yi (]nk : l nk hoặc l(nk
	\d{3}-\d{3}: 333-333
	\d{3}[-.]\d{3}: tìm được 333-333 hoặc 333.333 (lẫn một chút nếu có 4 số)
	\d{3}[-.]\d{3}[-.]\d{4} tìm được chính xác 333-333-4444 hoặc 333.333.4444.
	\(\d{3}[-.)]\d{3}[-.]\d{4} (333)333-4444 đụ má tìm ( bên ngoài phải thêm dấu \, còn bên trong [-.)] thì méo cần.
	
	đặc biệt : - hoặc ^ hoạt động cách khác:
	
	[a-z]
	[0-5]{3}: 
	[^0-5]{3}: giống !empty 
	[a^bc]{3}
	[a-z]
	\b[A-Za-z]{4}\b không chọn l3nk, chọn link
	\b\w{4}\b thì chọn cả 2.
	\b[A-Z][a-z]+\b tìm được các chữ đầu viết hoa đoạn văn hoặc sau dấu chấm.
	\b[A-Z][a-z]*\b tìm được cả I'm hoặc A a viết hoa ở đầu.

	(net|com) 
	quay về email :
	\w+@\w+\.(net|com|edu)
	match dấu chấm : [\w.]+@\w+\.(net|com|edu)
	
	
--------------------------------------------------------------------------------------------------------------------------------------------
- Capturing Groups: nhóm gói
	\d{3}-\d{3}-\d{3} bao bọc cả 2 cái này là group 0, từng cái sẽ là group nhỏ hơn
	$1 để thay đổi
	/1 ko nghe được:
	
	VD : \(?\d{3}[-.)]\d{3}[-.]\d{4}
	\(?(\d{3})[-.)]\d{3}[-.]\d{4} : đóng mở ngoặc (\d{3}) để đóng gói 
	$1 : cái méo gì ở groub 1 t đống mở ngoặc trên kia
	S4-xxx-xxxx: đổi đống này vào.
Mục tiêu là cách nó nhóm bằng () để tạo ra group rồi chuẩn bị cho thay đổi(replace)

	VD : \w+,\s+\w+ : word theo , theo while space theo word
	rồi đóng nhóm vào: (\w+),\s+(\w+)
	
	\[.* ngoặc vuông với tất cả mọi thứ đằng sau.
	\[.*\] ngoặc vuông với tất cả mọi thứ đằng sau.(kiểu này nó sẽ lấy hết cho đến khi có ngoặc đóng, kể cả có thêm 1 cặp nữa)
	\[.*?\] để lấy những phần thuộc [], cho đến cái n có thêm thì nó thì lấy trong [], còn lại không.
	
	\[(.*?)]\(http.*?)\)
--------------------------------------------------------------------------------------------------------------------------------------------

- Back References

	tìm các từ nào bị lặp nằm cạnh nhau

	\b(\w+)\s\1\b

--------------------------------------------------------------------------------------------------------------------------------------------

- regexp với js :

	var s = "hello"
	var r = /hello/
	new string("___");
	newRegExp("__");
	str.indexOf()
	str.length
	r.test(); (r ở đây là regex)
	str.match(cho regex vào đây) common
	
	test() 
	str.match()
	dùng g vào để quét hết, global
	i để case insensitive không phân biệt chữ hoa chữ thường, ngoại trừ [a-zA-Z]
	thử Capturing Groups sao ??????? nhớ gỡ g ra mới chơi được. (hoặc đọc tiếp dưới)








```