import React, { Component } from "react";
import { Form, Card, Label } from "antd";

const setTitle = (title) => (WrappedComponent) => {
  return class extends React.Component {
    componentDidMount() {

    }
    render() {
      return <WrappedComponent {...this.props} title={title} />
    }
  }
};

@setTitle("test")
class Home extends Component {
  constructor(props) {
    super(props);
    this.state = {};
  }

  componentDidMount() {
    console.log(this.props);
  }

  render() {
    return (
      <Card bodyStyle={{ padding: 5 }} style={{ width: "100%" }}>
        <div>Home Page</div>
      </Card>
    );
  }
}


export default Home;
