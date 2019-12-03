all in 1 file store.js
```
import { mocks } from './constants';

const NEW_TODO_CHANGED = 'NEW_TODO_CHANGED';
const NEW_UPDATE_CHANGED = 'NEW_UPDATE_CHANGED';
const ADD_TODO = 'ADD_TODO';
const TAKE_INDEX = 'TAKE_INDEX';
const UPDATE_TODO = 'UPDATE_TODO';
const REMOVE_TODO = 'REMOVE_TODO';



const abcState = {
        newUpdate: '',
        newTodo: '',
        categories: mocks.categories,
        takeIndex:''
    };

export const actions = {
    newTodoChanged(newTodo) {
        return {
            type: NEW_TODO_CHANGED,
            newTodo
        };
    },
    newUpdateChanged(newUpdate) {
        return {
            type: NEW_UPDATE_CHANGED,
            newUpdate
        };
    },
    addTodo(todo) {
        return {
            type: ADD_TODO,
            todo
        };
    },
    takeIndex(takeIndex) {
        return {
            type: TAKE_INDEX,
            takeIndex
        }
    },
    updateTodo(index) {
        return {
            type: UPDATE_TODO,
            index
        }
    },
    removeTodo(index) {
        return {
            type: REMOVE_TODO,
            index
        }
    }
}

export function reducer(state = abcState, action) {
    switch (action.type) {
        case NEW_TODO_CHANGED:{
            return {
                ...state,
                newTodo: action.newTodo
            };
        }
        case NEW_UPDATE_CHANGED:{
            return {
                ...state,
                newUpdate: action.newUpdate
            };
        }
        case ADD_TODO: {
            return {
                ...state,
                categories: [...state.categories, action.todo]
            }
        }
        case TAKE_INDEX: {
            return {
                ...state,
                takeIndex: action.takeIndex
            }
        }
        case UPDATE_TODO: {
            const a = state.categories[state.takeIndex].id
            let categories = [...state.categories]
            categories.splice(state.takeIndex, 1, {id : a, name: state.newUpdate})
            return {
                ...state,
                categories
            }
        }
        case REMOVE_TODO: {
            const categories = [...state.categories];
                categories.splice(action.index, 1);
            return {
                ...state,
                categories
            }
        }
        default:
            return state;
    }
    return state;
}
```
sigupscreen.js
```
import React, { Component } from 'react';
import { connect } from 'react-redux';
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

import { actions } from '../store';


class SignUpScreen extends Component {
    constructor() {
        super();
        this.state = {
            showTerms: false,
        };
    }

    buttonSubmitted(event) {
        event.preventDefault();
        Keyboard.dismiss()

        this.props.onAddTodo({
            id: this.props.newTodo,
            name: this.props.newTodo,
        });

        this.props.onNewTodoChanged('');
    }

    editTodo(index) {
        this.props.onUpdateTodo(index);
        Keyboard.dismiss()
        this.setState({ showTerms: false })
    }

    onPressEdit(index) {
        this.setState({ showTerms: true })
        this.props.onTakeIndex(index);
        this.props.onNewUpdateChanged('');
    }

    offShowTerms() {
        this.setState({ showTerms: false })
    }


    render() {
        const { categories, updateId } = this.props;
        const { showTerms } = this.state;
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
                        onChangeText={(event) => this.props.onNewTodoChanged(event)} 
                        id="newTodo" name="newTodo"
                        value={this.props.newTodo}
                    />
                </Item>
                <Button block onPress={(event) => this.buttonSubmitted(event)}>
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
                                removeTodo={() => this.props.onRemoveTodo(index)}
                                onPressEdit={() => this.onPressEdit(index)}
                            />
                        )
                    })}
                </Content>
                    <ShowEditComponent 
                        showTerms={showTerms}
                        offShowTerms={() => this.offShowTerms()}
                        updateId={updateId}
                        editTodo={() => this.editTodo()}
                        onChangeText={(event) => this.props.onNewUpdateChanged(event)}
                    />
        </Container>
        )
    }
}



const styles = StyleSheet.create({

});

function mapStateToProps(state) {
    return {
        newUpdate: state.newUpdate,
        newTodo: state.newTodo,
        categories: state.categories,
        takeUpdate: state.takeUpdate,
    }
}

function mapDispatchToProps(dispatch) {
    return {
        onNewTodoChanged(newTodo) {
            dispatch(actions.newTodoChanged(newTodo));
        },
        onNewUpdateChanged(updateTodo) {
            dispatch(actions.newUpdateChanged(updateTodo));
        },
        onAddTodo(todo) {
            dispatch(actions.addTodo(todo));
        },
        onTakeIndex(takeIndex) {
            dispatch(actions.takeIndex(takeIndex));
        },
        onUpdateTodo(index) {
            dispatch(actions.updateTodo(index));
        },
        onRemoveTodo(index) {
            dispatch(actions.removeTodo(index));
        }
    }
}

export default connect(mapStateToProps, mapDispatchToProps)(SignUpScreen);

// sửa xóa, arlet xóa hay không, modal để sửa.
// swipe to show delete react native

// cho 1 place holder vào để check input không được rỗng.

// react-native-swipe-list-view
```
