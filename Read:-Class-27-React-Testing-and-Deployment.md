# Shallow Rendering API 
Shallow rendering is useful to constrain the user to testa component as a unit, and ensures that the tests are not indirectly asserting on behavior of child components. 
## Arguments
1. `node`(`ReactElement`): The node to render
2. `options`(`Object`[optional])
## Returns
`ShallowWrapper`: The wrapper instance around the rendered output. 
- Example:
```
it('renders three <Foo /> components', () => {
  const wrapper = shallow(<MyComponent />);
  expect(wrapper.find(Foo)).to.have.lengthOf(3);
});
```
# Static Rendering API
Use enzyme's `render` function to generate HTML from your React tree, and analyze the resulting HTML structure. `render` returns a wrapper very similar to the other renderers in enzyme, `mount` and `shallow`; the difference is that `render` uses a third party HTML parsing and traversal library called Cheerio. 
- Example: 
```
it('rendered the title', () => {
  const wrapper = render(<Foo title="unique" />);
  expect(wrapper.text()).to.contain('unique');
});
```
# Full Rendering API(mount)
Full DOM rendering is ideal for use cases where the components may interact with DOM APIs or need to test components that are wrapped in higher order components. 

Full DOM rendering requires that a full DOM API be available at the global scope. This means it must be run in an environment that at resembles a browser environment. 

Unlike shallow or static rendering, full rendering actually mounts the component in the DOM, which means that tests can affect each other if they are all using the same DOM. When writing tests, if necessary, use `.unmount()` or something similar as cleanup. 

# Snapshot Testing
Snapshot tests are a very useful tool when you want to make sure your UI does not change unexpectedly.

A typical snapshot test case for a mobile app renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test. 
