```
import React, { Component } from 'react';
import MaterialIcons from 'react-native-vector-icons/MaterialIcons';
import {
    StyleSheet,
    Keyboard,
    Alert, 
} from 'react-native';

import { Container, Card, Header, Left, Body, Title, Right, Button, Icon, 
    H2, Content, Item, Label, Input, Text } from 'native-base';


export default class SignUpScreen extends Component {
    state = {
        email: "",
        username: "",
        password: "",
        errors: [],
        toggleSecure: false,
    }
    
    handleSignUp() {
        console.log('Cancel Pressed');
        const { email, username, password } = this.state;
        const errors = [];

        Keyboard.dismiss();
        this.setState({ loading: true });


        if ( email.trim() === "") Alert.alert('pls, input email'), errors.push('email') 
            else if (username.trim() ==="") Alert.alert('pls, input username'), errors.push('username')
            else if (password.trim() ==="") Alert.alert('pls, input password'), errors.push('password')

            console.log(errors);

        this.setState({ errors, loading: false });
        if (!errors.length) {
            Alert.alert(
                'Success',
                ` Email: ${email} \n Username: ${username} \n Password: ${password}`,
                [
                {
                    text: 'Continue',
                    onPress: () => console.log('Continue Pressed'),
                }
                ],
            )
        }
    }

    renderToggle() {
        const { toggleSecure } = this.state;

        return (
            <Button transparent
                style={styles.toggle}
                onPress={() => this.setState({ toggleSecure: !toggleSecure })}
            >
                {
                <MaterialIcons
                    color="gray"
                    size={20 * 1.35}
                    name={!toggleSecure ? "remove-red-eye" : "panorama-fish-eye"}
                />
                }
            </Button>
        );
    }

    render() {
        const { errors, toggleSecure } = this.state;
        const hasErrors = key => errors.includes(key) ? styles.hasErrors : null;
        return (
        <Container>
            <Header>
                <Left>
                    <Button transparent>
                        <Icon name='arrow-back'/>
                    </Button>
                </Left>
                    <Body>
                    <Title><H2 style={{ color: "white" }}>SignUp</H2></Title>
                    </Body>
                <Right>
                </Right>
            </Header>
            <Content padder contentContainerStyle={{ justifyContent: 'center', flex: 1}}>
                <Card transparent style={styles.cardStyle}>
                <Item stackedLabel last>
                    <Label>Email</Label>
                    <Input 
                        defaultValue={this.state.email}
                        onChangeText={text => this.setState({ email: text })}
                    />
                </Item>
                <Item stackedLabel last>
                    <Label>Username</Label>
                    <Input 
                        defaultValue={this.state.username}
                        onChangeText={text => this.setState({ username: text })}
                    />
                </Item>
                <Item stackedLabel last>
                    <Label>Password</Label>
                    <Input
                        secureTextEntry={toggleSecure ? false : true}
                        defaultValue={this.state.password}
                        onChangeText={text => this.setState({ password: text })}
                    />
                    {this.renderToggle()}
                </Item>
                <Button block rounded 
                style={{ height: 53, marginBottom: 10 , marginTop: 20}} 
                onPress={() => this.handleSignUp()}>
                    <Text>Sign Up</Text>
                </Button>
                </Card>
            </Content>
        </Container>
        )
    }
}

const styles = StyleSheet.create({
    cardStyle: {
        padding: 25,
    },
    hasErrors: {
        borderBottomColor: 'red',
    },
    toggle: {
        position: 'absolute',
        width: 30,
        height: 40,
        top: 30,
        right: 0,
        backgroundColor: null,
    }
});

```