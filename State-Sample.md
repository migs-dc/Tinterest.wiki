```js
{  
entities: {  
  users: {  
    "6": {  
      id: 6,  
      username: "scorchdecorate",  
      email: "lata_macey@pmail.com" 
    },
    28: {  
      id: 28,  
      username: "royalcoriander",  
      email: "tihana_darja@fmail.com"  
    }  
  },  

  pins: {  
    "7": {  
      id: 7,  
      userId: "6",  
      title: "sunflowers"  
      imageUrl:   "https://hosstools.com/wp-content/uploads/2020/10/black-oil-sunflower.jpg"  
    },  
    "12": {  
      id: 12,  
      userId: "28",  
      title: "royal blue goes well with peach"  
      imageUrl: "shorturl.at/iEQ45"  
    },  
  },  

  boards: {  
    "1": {  
      id: 1,  
      userId: "6",  
      title: "flowers"   
    },  
    "1": {  
      id: 1,  
      userId: "28",  
      title: "royal blue complement"   
    }  
  }  

  ui: {  
    loading: true/false  
    modal: true/false  
    darkmode: true/false  
  },  

  errors: {  
    login: ["Incorrect username or password"],  
    pinForm: ["title cannot be empty"],  
    pinForm: ["title already taken"],  
    boardForm: ["title cannot be empty"]  
    boardForm: ["title already taken"],  
  },  

  session: { currentUserId: 6 }  
}

```