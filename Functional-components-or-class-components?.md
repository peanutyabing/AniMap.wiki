Welcome! This is the third project I worked on using React, written fully in functional components. I have built a project using only class components (check out [Waffle](https://github.com/peanutyabing/project-waffle)), and have tried writing in class components, then re-writing them into functional components. I would not recommend doing the latter for complex projects - blood and tears were shed when I re-wrote [Rocketgram](https://github.com/peanutyabing/rocketgram) - as the use of either class or functional components should be an upstream decision that determines app design and structuring of components. In this post, I will share some reflections about the advantages of each type of component, and why it is better to choose either of them and stick with it.

## The case for class components
I build my first two React projects with class components, simply because it felt more comfortable. Class components have been around since React was introduced, and offers a wide range of lifecycle methods that provide flexibility for rendering components and state management. For example, `shouldComponentUpdate()` lets React know if a component’s output is not affected by the current change in state or props, and allows us to skip the default re-rendering of certain components on every state change. This can help to avoid unnecessary re-renders and improve performance. There is no strict equivalent of `shouldComponentUpdate()` in functional components, and React recommends that components be re-rendered upon state changes. If needed, we can wrap child components in a higher order component React.memo to skip re-rending of the child due to changes of the parent's state (read more about it [here](https://www.developerway.com/posts/pure-components-vs-functional-and-hooks#part2)).

## The case for functional components

### Separation of concerns
On the other hand, the more commonly used lifecycle methods `componentDidMount()` and `componentDidUpdate()` can be rewritten as Effect hooks in a functional component. This helps us maintain neater separation of concerns, so that one block of code does exactly one thing. For example, in AniMap, we need to do two things when the app loads:
1. If the user has not logged in, show the modal form for them to log in or sign up; and
2. Add a listener to trigger an update of the user information in local state, whenever the user's authentication state changes (for example, if a user has just signed in).

In a class component, I would put write both into the `componentDidMount()` method:
```JavaScript
class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      user: null,
      logInModalShow: false,
    };
  }

  componentDidMount() {
    // concern #1
    if (!user.email) {
      this.setState({ logInModalShow: true });
    }

    // concern #2
    onAuthStateChanged(auth, (currentUser) => {
      if (currentUser) {
        this.setState({ user: currentUser });
      } else {
        this.setState({ user: null });
      }
    });
  }

  render() {
    return (
      <>
        <div>Some exciting content</div>
        <LoginModal show={logInModalShow} />
      </>
    );
  }
}
```

The `componentDidMount()` method turns out quite long, as it tries to do two separate things. Further, notice that concern #1 has not been fully addressed - if a user logs out, then logs back in, depending on what is rendered, the change in user state may not trigger a re-rendering of the component, and hence, `componentDidMount()` will not be called, and the logInModalShow state will not be updated again. Hence, I will need to additionally address concern #1 with `componentDidUpdate()`, to update the logInModalShow state when the user state changes.

A functional component would address the concerns more succinctly:
```Javascript
function App() {
  const [user, setUser] = useState(null);
  const [logInModalShow, setLogInModalShow] = useState(false);
  // concern #1
  useEffect(() => {
    if (!user.email) {
      setLogInModalShow(true);
    } 
  }, [user]);

  // concern #2
  useEffect(() => {
    onAuthStateChanged(auth, (user) => {
      if (user) {
        setUser(user);
      } else {
        setUser(null);
      }
    });
  }, []);

  return (
          <>
             <div>Some exciting content</div>
             <LoginModal show={logInModalShow} />
          </>
  )
}
```
There are two advantages: not only was I able to separate concern #1 and concern #2 with two `useEffect()` hooks, the first hook is called both when the component mounts, and when the `user` state changes. 

### Using hooks to our advantage
When Hooks were introduced in React 16.8, they enabled developers to add state and access lifecycle features to functional components without using classes. Since then, many third party libraries use hooks to provide additional functionalities with minimal boilerplate code. For example, [React Router](https://reactrouter.com/en/main) provides nearly 30 hooks to handle the router state while keeping the code easy-to-read, resulting in smaller and more maintainable components. 

## Final thoughts/ TLDR: should all class components be re-written to functional components?
React's official position is that [it would not be necessary to re-write all class components into functional components](https://legacy.reactjs.org/docs/hooks-intro.html#gradual-adoption-strategy). Class components will continue to be supported, and can be used in the same application as functional components. Hence, if the class components that are working well, there is no need to rush to re-write them. Re-writing from class to functional components can take time. As functional components work better with smaller, reusable parts, during the re-write, substantial refactoring may be needed to split up bigger components.

However, if you are creating new components, it may be a good idea to consider functional components with hooks from the get-go, to take advantage of its simpler syntax, better readability and reusability, and access to a wide range of hook-based third party libraries.