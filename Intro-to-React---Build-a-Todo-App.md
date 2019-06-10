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
 * []What are components?
 * []What are props?
 * []Create a TodoList Component
 * []Pass the todo array down with props
 * []Pass the mark done function down with props
 * []Pass the remove todo function down with props
 * []Create a TodoItem Component
 * []Pass the todo down with props
 * []Pass the mark done function down with props
 * []Pass the remove todo function down with props
 * []Create a Form Component
 * []Pass the add todo function down with props