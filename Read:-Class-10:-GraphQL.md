# Creating a GraphQL Server with Node.js and Express
**GraphQL** is a language that enables you to provide a complete and understandable description of the data in your API. It gives clients the ability to ask for exactly what they need. 
- Some advantages of GraphQL include:
  - Declarative: query responses are decided by the client rather than the server. A GraphQL query returns exactly what a client asks for.
  - Compositional: a GraphQL query itself is a hierarchical set of fields. The query is shaped just like the data it returns. It is a natural way for product engineers to describe data requirements.
  - Strongly-typed: a GraphQL query can be ensured to be valid within a GraphQL type system at development time allowing the server to make guarantees about the response. 

## Creating a Basic GraphQL Server with Express
- GraphQL Schema: used to describe the complete API's type system. It includes the complete set of data and defines how a client can access that data. Each time the client makes an API call, the call is validated against the schema. 
- Example: 
```
// GraphQL schema
let schema = buildSchema(`
  type Query {
     message: String
  }
`); 
```
- Root resolver: contains the mapping of actions to functions. 
- A simple example:
```
// Root resolver
var root = {
  message: () => 'Hello World!'
};
```
- graphiql: the Express server is created with a GraphQL endpoint: `/graphql`. To create the GraphQL endpoint first a new express instance is stored in app. Next the `app.use` method is called two parameters are provided. 
- Example: 
```
// Create an express server and a GraphQL endpoint
let app = express();
app.use('/graphql', express_graphql({
  schema: schema,
  rootValue: root,
  graphiql: true
}));
```
### 3 important configuration properties for GraphQL
- _schema_: the GraphQL schema which should be attached to the specific endpoint
- _rootValue_: the root resolver object
- _graphiql_: must be set to _true_ to enable the GraphiQL tool when accessing the endpoint in the browser. By using this tool you can directly write your queries in the browser and tryout the endpoint. 