Apollo takes your GraphQL queries, takes the schema and generate Java classes from it. Let’s explore how it works

- Create a folder under **src/main** on the same level as your **java/res** folder. You can name the folder anything, but I name it `graphql`.
- Add your **schema.json** file to this folder. Schema.json if the file that describes your GraphQL API, all fields, input arguments etc. Sample schema file [here](https://github.com/apollographql/apollo-android/blob/master/apollo-sample/src/main/graphql/com/apollographql/apollo/sample/schema.json)
- Add your GraphQL query file with a **.graphql extension** in the same folder, this queries will be then used by Apollo Codegen to generate the data model for the response. Sample GraphQL files [here](https://github.com/apollographql/apollo-android/blob/master/apollo-sample/src/main/graphql/com/apollographql/apollo/sample/GithuntFeedQuery.graphql)

After adding your schema and graphql files, rebuild the project. Apollo will parse the queries and schema and generate code for you. Once your build is complete, you can explore the generated files by going to **app/build/generated/source/apollo** folder.
