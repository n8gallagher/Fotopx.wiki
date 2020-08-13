




**Sample State**
```js
{
  entities:{
      users: {
          5: {id: 5, 
              username: "fordPrefect42" 
              },
          143: {id: 143,
              username: "michewakka" 
              },
          17: {id: 17,
              username: "n8gallagher"            
              }
      },
      photos: {
          1889: {id: 1889,
              title: "rain on green hilltops",
              description: "heavy downpour over the rocky mountains in spring",
              userId: 204,
              }
          1: {id: 1,
              title: "xor",
              description: "abstract lighting on wall",
              userId: 2              
            }

      }
  },
  ui: {
      loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    photoForm: ["Photo title cannot be blank"],
  },
  session: { currentUserId: 25 }
  }

}
```
