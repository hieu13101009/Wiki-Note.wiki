 * [x]What is react?
 * [x]What is JSX?
 * [x]create-react-app
 * [x]Show message from state on page
 * [x]Create New Todo Form
 * [x]Call a function when the form is submitted
 * [x]Create a string property on our state to store the user input
 * [x]Listen for when the input changes and update state
 * [x]Log the user input when the form is submitted
 * [x]Create an array property on our state for todos
 * [x]Add a new todo into the todos array, with done: false
 * [x]Show the todos in a list
 * [x]Clear the form after the form submitted
 * [x]Check done on a todo to mark it as done
 * [x]Show a line through the todo text
 * [x]Add a button to remove a todo
 * [x]Add a button to mark all todos as done
# Bản ghi chú riêng:
```
Bản ghi chú riêng:
import React, {Component} from 'react';
import './App.css';

class App extends Component {
  constructor(){
    super();
    this.state = { // never mutate or modiffy state, muốn thì tạo mới.
      message: 'Hello coder',
      newTodo: '', //Bước 4: Tạo chỗ chứa chuỗi người dùng nhập vào trên state để người dùng nhập vào
      todos: [
        {
          title: 'learn react',
          done: false
        },
        {
          title: 'learn jsx',
          done: false
        },
      ], //Bước 8: Tạo chỗ chữa array người dùng nhập vào trên state để người dùng nhập vào
    };
  }
  // Bước 5: Sử dụng sự kiện lắng nghe người dùng nhập vào, rồi cần một method viết ngoài
  newTodoChanged(event) {
    console.log(event.target.value);
    // Mỗi khi input value được đánh vào, nó sẽ log ra.
    // ```
    // h
    // he
    // hel
    // hell
    // hello
    // ```
  
  // Bước 6: Giờ thì chúng ta muốn lấy cái value từ event mà người dùng vừa nhập vào và update cái state của chúng ta.
  // , Và muốn newTodo chứa cái value đó từ cái form mang lại.
  // Để làm điều đó, ta sử dụng setState
    this.setState({ // This cần sửa dụng fat arrow function để xử lý vấn đề ràng buộc componnent
      newTodo: event.target.value
    });
  }

  // Bước 3: Tạo 1 nút submitt và 1 function khi form submitted
  formSubmitted(event){
    event.preventDefault(); // Khi mà form bấm nút submit, cần 1 hành động ngăn chặn điều đó
    console.log(this.state.newTodo); // Bước 7: log những gì user nhập vào ra. để ý this.
    // Bước 8: array ...
    
    this.setState({ // This cần sửa dụng fat arrow function để xử lý vấn đề ràng buộc componnent
      newTodo: '', // Bước 9: clear sau khi nhập vào, cho 1 cái string rỗng, cần khai báo value bên dưới để form biết.

      todos: [...this.state.todos, {  // lấy 2 cái trên array kia kìa, put chúng nó vào 1 new array mà 
        // chúng ta đã định nghĩa sẵn, và ở cuối array đặt 1 new object là title và done property.
        title: this.state.newTodo,
        done: false
      }],
    });
  }

  checkBoxTodo(event, index) {
    console.log(event.target.checked);
    const todos = [...this.state.todos]; //copy the array
    todos[index] = {
      ...todos[index], //copy the todo
    done : event.target.checked
    }; //update done property on copies
    // chỉ vì muốn cho react copy of state với update cuối cùng
    this.setState({
        todos
    });
  }

  // Add a button to remove a todo
  removeTodo(index) {
    const todos = [...this.state.todos]; //copy the array
    todos.splice(index, 1);

    this.setState({
      todos
  });
  }

  // Add a button to mark all todos as done vào from tạo nút trước
  allDone() {
    const todos = this.state.todos.map(todo => {
      return {
        title: todo.title,
        done: true
      }
    });

    this.setState({
      todos
    });
  }

  // Bước 5: Listen for when the input changes and update state
  render() {
    return (
      <div className="App">
        <h3 // bước 1: gọi message từ state, hiển thị trên page.
        >
          {this.state.message}
        </h3>
        <form // Bước 2: Tạo form của newTodo
          onSubmit={this.formSubmitted.bind(this)} 
          // có thể bind được kiểu này, vì trong render function tham chiếu đến component, tiếp xúc dùng fat arrow funtion
        >
          <label htmlFor="newTodo">New Todo</label>
          <input onChange={(event)=> this.newTodoChanged(event)} // Bước 5: Sử dụng sự kiện lắng nghe người dùng nhập vào, 
           id="newTodo" name="newTodo" value={this.state.newTodo} /> 
          <button // Bước 3: Tạo 1 nút submitt và 1 function khi form submitted
            type="submit">Add Todo
          </button>
          <button onClick={() => this.allDone()}>All Done</button>
        </form>
        <ul // Bước 9: Show the todos in a list
        > 
        
          {this.state.todos.map((todo, index) => { // Bước 10: dùng check box với map với index
            return (<li key={todo.title}>
              <input // Bước 10: thêm check box, onchenge vào
                onChange={(event) =>  this.checkBoxTodo(event, index)}
                type="checkbox" checked={todo.done} />
              <span // bước 11: một cái gạch khi xong Show a line through the todo text
                style={{textDecoration: todo.done ? 'line-through': 'inherit'}}
                >{todo.title}
              </span>
              <button onClick={() => this.removeTodo(index)}>Remove</button>
              </li>)
          })}
        </ul>
      </div>
    );
  }
}

export default App;

```
# Bản code mẫu commit 1: initial commit with basic todo app
```
import React, { Component } from 'react';
import './App.css';

class App extends Component {
  constructor() {
    super();
    this.state = {
      message: 'Hello Coding Garden!!',
      newTodo: '',
      todos: [{
        title: 'Learn React',
        done: false
      }, {
        title: 'Learn JSX',
        done: false
      }]
    };
  }

  newTodoChanged(event) {
    this.setState({
      newTodo: event.target.value
    });
  }

  formSubmitted(event) {
    event.preventDefault();

    this.setState({
      newTodo: '',
      todos: [...this.state.todos, {
        title: this.state.newTodo,
        done: false
      }]
    });
  }

  render() {
    return (
      <div className="App">
        <h3>{this.state.message}</h3>
        <form onSubmit={(event) => this.formSubmitted(event)}>
          <label htmlFor="newTodo">New Todo</label>
          <input onChange={(event) => this.newTodoChanged(event)} id="newTodo" name="newTodo" value={this.state.newTodo} />
          <button type="submit">Add Todo</button>
        </form>
        <ul>
          {this.state.todos.map(todo => {
            return <li key={todo.title}>{todo.title}</li>
          })}
        </ul>
      </div>
    );
  }
}

export default App;
```
# Bản số 2: Add line through, remove, all done
```
import React, { Component } from 'react';
import './App.css';

class App extends Component { 
  constructor() {
    super();
    this.state = {
      message: 'Hello Coding Garden!!',
      newTodo: '',
      todos: [{
        title: 'Learn React',
        done: false
      }, {
        title: 'Learn JSX',
        done: false
      }]
    };
  }

  newTodoChanged(event) {
    this.setState({
      newTodo: event.target.value
    });
  }

  formSubmitted(event) {
    event.preventDefault();

    this.setState({
      newTodo: '',
      todos: [...this.state.todos, {
        title: this.state.newTodo,
        done: false
      }]
    });
  }

  toggleTodoDone(event, index) {
    const todos = [...this.state.todos]; // copy the array
    todos[index] = {
      ...todos[index],
      done: event.target.checked // update done property on copied todo
    }; // copy the todo can also use Object.assign
    this.setState({
      todos
    });
  }

  removeTodo(index) {
    const todos = [...this.state.todos]; // copy the array
    todos.splice(index, 1);

    this.setState({
      todos
    });
  }

  allDone() {
    const todos = this.state.todos.map(todo => {
      return {
        title: todo.title, // can also do ...todo
        done: true
      };
    });

    this.setState({
      todos
    });
  }

  render() {
    return (
      <div className="App">
        <h3>{this.state.message}</h3>
        <form onSubmit={(event) => this.formSubmitted(event)}>
          <label htmlFor="newTodo">New Todo</label>
          <input onChange={(event) => this.newTodoChanged(event)} id="newTodo" name="newTodo" value={this.state.newTodo} />
          <button type="submit">Add Todo</button>
        </form>
        <button onClick={() => this.allDone()}>All Done</button>
        <ul>
          {this.state.todos.map((todo, index) => {
            return (<li key={todo.title}>
              <input onChange={(event) => this.toggleTodoDone(event, index)} type="checkbox" checked={todo.done} />
              {/* <span style={{
                textDecoration: todo.done ? 'line-through' : 'inherit'
              }}>{todo.title}</span> */}
              <span className={todo.done ? 'done' : ''}>{todo.title}</span>
              <button onClick={() => this.removeTodo(index)}>Remove</button>
            </li>)
          })}
        </ul>
      </div>
    );
  }
}

export default App;
```
# Review tổng
```
// Chúng ta có 1 component gọi là App
// Và có state trên đó
// Nó có message, cái nơi chứa tiêu đề in ra page
// Nó có newTodo property, nơi ghi những the curen value của form
// Nó có array về todos, mỗi todos có title và done property
// Chúng ta có 1 vài event
// newTodoChanged() được call, khi mà input value từ form thay đổi.
// So, khi nó thay đổi. Chúng ta được update state. Chúng ta set newTodo, cái value cuối cùng mà người dùng nhập vào.
// Chúng ta có formSubmitted() và preventDfault() là làm động tác về xử lý js, việc ngăn chặn form nhập.
// Và set state ở đây, 1 việc làm là, set newTodo:'' để nó clear sau khi người dùng nhập vào,
// Rồi chúng ta update todos 1 array mới, với nhữngtodo đã có và rồi 1 array todo mới sẽ được hiển thị ra ở cuối array.
// toggleTodoDone() tạo ra 1 copy array, coppy đống index trong array, rồi update done property trong đống index đó.
// basicly: đoạn spressss sẽ lấy hết hiện hữu property, add chúng vào object, và khi việc đó xong.
// Khi mà có done property, nó sẽ được overwriten cho value mà done đang sử hữu.
// removeTodo() sẽ coppy array, rồi splice cái array, sau khi modifine(sửa đổi), nhả ra đống được copy, cho ra được index
// rồi update state tobe a new array, cái mà nó thiếu index được loại ra.
// allDone() map over todo, để tạo ra new array, và mỗi todo nằm trong array đó với mỗi property, nhưng done là true hết
// Còn lại là View
// display message ở top
// ta có form với onSubmit event, chúng ta dùng fat arorw ở đây đỡ phải bind, that ways khi mà function được gọi bên trong function
// khi mà this sử dụng.
// ta có input event, khi mà user enter the value, event khai hỏa, và update state
// và setting the value of this input, tobe the value on state
// every time, the input value thay đổi, function được gọi, it get update cho state, when you update state, the render function sẽ run again, 
// khi render function sẽ run again, value sẽ là value cuối cùng khi mà chúng ta setstate, khi mà trước chúng ta render.
// có 1 nút all done, you click that, it's create a coppy of the array, and then copy every object, setting done thành true hết.
//Rồi chúng ta dùng hàm map, cho array from state, to create new list items, for every thing inside that state
// element trong map luôn cần key.
// everry todo has input box, and we have một event, khi input box check changed, nó gọi hàm toggleTodoDone(), passing the index of todo we want to set it done
// we fine that todo, create the coppy and update the property
// and we all so, binding the check value tobe the done property
// so went we set state tobe done, this rerender rồi show us checked.
// bind to the other style kiểu dùng className
// Cuối cùng có 1 remove  button, với việc just pass index of the todo. that how we put around of the array.
```
# Nhiều concept 
```
spread 1 obj, 1 array, binding hoặc dùng fat arow function, class key word, tất cả đều là javascript using with react.
binding the style,
```

 * [x]What are components?
 * [x]What are props?
 * [x]Create a TodoList Component
 * [x]Pass the todo array down with props
 * [x]Pass the mark done function down with props
 * [x]Pass the remove todo function down with props
 * [x]Create a TodoItem Component
 * [x]Pass the todo down with props
 * [x]Pass the mark done function down with props
 * [x]Pass the remove todo function down with props
 * [x]Create a Form Component
 * [x]xPass the add todo function down with props