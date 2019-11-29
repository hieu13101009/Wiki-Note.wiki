- Class component
```
import React, { Component } from 'react';
import MaterialIcons from 'react-native-vector-icons/MaterialIcons';
import {
    StyleSheet,
    Keyboard,
    Alert, 
} from 'react-native';

import { Container, Card, Header, Left, Body, Title, Right, Button, Icon, 
    H2, Content, Item, Label, Input, Text, Form, CardItem, Thumbnail, Image } from 'native-base';

import TodoListComponent from '../components/TodoListComponent';
import ShowEditComponent from '../components/ShowEditComponent';
import { theme, mocks } from '../constants';


export default class SignUpScreen extends Component {
    constructor() {
        super();
        this.state = {
            newUpdate: '',
            newTodo: '',
            categories: mocks.categories,
            showTerms: false,
            update:''
        };
    }

    newTodoChanged(event) {
        console.log('newTodoChanged');
        console.log(event);
        this.setState({
            newTodo: event
        });
    }

    newUpdateChanged(event) {
        console.log('newUpdateChanged');
        console.log(event);
        this.setState({
            newUpdate: event
        });
    }

    formSubmitted(event) {
        console.log('formSubmitted');
        console.log(this.state.newTodo);
        Keyboard.dismiss()
        this.setState({
            newTodo: '',
            categories: [...this.state.categories, {
                id: this.state.newTodo,
                name: this.state.newTodo,
            }]
        });
    }

    removeTodo(index) {
        console.log('removeTodo');
        alert(index)
        const categories = [...this.state.categories];
        categories.splice(index, 1);

        this.setState({
            categories
        });
    }

    editTodo() {
        const a = this.state.categories[this.state.update].id
        alert(a + '   ' + this.state.newUpdate)
        let ids = [...this.state.categories]
        ids.splice(this.state.update, 1, {id : a, name: this.state.newUpdate})
        this.setState({
            newUpdate: '',
            categories: ids,
            showTerms: false
        });
        Keyboard.dismiss()
    }

    onPressEdit(index) {
        this.setState({ showTerms: true , update: index })
    }

    offShowTerms() {
        this.setState({ showTerms: false })
    }


    render() {
        const { categories, showTerms, update } = this.state;
        return (
        <Container>
            <Header>
                <Left>
                    <Button transparent>
                        <Icon name='arrow-back'/>
                    </Button>
                </Left>
                    <Body>
                    <Title><H2 style={{ color: "white" }}>Todo List</H2></Title>
                    </Body>
                <Right>
                </Right>
            </Header>
                <Item fixedLabel>
                    <Input 
                        placeholder="Input here"
                        onChangeText={(event) => this.newTodoChanged(event)} 
                        id="newTodo" name="newTodo"
                        value={this.state.newTodo}
                    />
                </Item>
                <Button block onPress={(event) => this.formSubmitted(event)}>
                    <MaterialIcons
                        color="white"
                        size={20 * 1.35}
                        name="add"
                    />
                </Button>
                <Content padder>
                    {categories.map((category, index) => {
                        return (
                            <TodoListComponent
                                key={category.id}
                                value={category}
                                removeTodo={() => this.removeTodo(index)}
                                onPressEdit={() => this.onPressEdit(index)}
                            />
                        )
                    })}
                </Content>
                    <ShowEditComponent 
                        showTerms={showTerms} 
                        offShowTerms={() => this.offShowTerms()}
                        update={update}
                        editTodo={() => this.editTodo()}
                        onChangeText={(event) => this.newUpdateChanged(event)}
                    />
        </Container>
        )
    }
}

const styles = StyleSheet.create({

});

// sửa xóa, arlet xóa hay không, modal để sửa.
// swipe to show delete react native

// cho 1 place holder vào để check input không được rỗng.

// react-native-swipe-list-view
```

- Function componen 1
```
import React from 'react'

import {
    Text,
    StyleSheet,
    TouchableOpacity,
} from 'react-native';

import MaterialIcons from 'react-native-vector-icons/MaterialIcons';
import Modal from 'react-native-modal';


import { Container, Card, Header, Left, Body, Title, Right, Button, Icon, 
    H2, Content, Item, Label, Input, ListItem, Radio, CardItem } from 'native-base';

const ShowEditComponent = ({ ...props}) =>
        <Modal isVisible={props.showTerms}
        >
            <Card>
                <Item fixedLabel>
                <Text>{props.update}</Text>
                    <Input placeholder='input here' onChangeText={props.onChangeText}
                    />
                </Item>
                <Button gradient onPress={props.offShowTerms}>
                    <Text center white>Cancel</Text>
                </Button>
                <Button gradient onPress={props.editTodo}>
                    <Text center white>Update</Text>
                </Button>
            </Card>
        </Modal>
export default ShowEditComponent;

const styles = StyleSheet.create({

});

```
- Function componen 2
```
import React from 'react'
import {
    Text,
    StyleSheet,
    TouchableOpacity,
    Keyboard,
    Flat
} from 'react-native';

import MaterialIcons from 'react-native-vector-icons/MaterialIcons';

import { Container, Card, Header, Left, Body, Title, Right, Button, Icon, 
    H2, Content, Item, Label, Input, ListItem, Radio } from 'native-base';
import Swipeout from 'react-native-swipeout';


var swipeoutBtns = [
    {
        text: 'Button'
    }
]
const TodoListComponent = ({ ...props}) => 
<Swipeout right={swipeoutBtns}>
    <ListItem>
        <Left>
            <Text>{props.value.name}</Text>
        </Left>
            
        <Right></Right>
        <Button transparent light >
            <TouchableOpacity onPress={props.onPressEdit}>
                <MaterialIcons
                    color="gray"
                    size={20 * 1.35}
                    name="edit"
                />
            </TouchableOpacity>
        </Button>
        <Button transparent light >
            <TouchableOpacity onPress={props.removeTodo}>
                <MaterialIcons
                    color="gray"
                    size={20 * 1.35}
                    name="delete"
                />
            </TouchableOpacity>
        </Button>
    </ListItem>
</Swipeout>

export default TodoListComponent;

const styles = StyleSheet.create({

});

```