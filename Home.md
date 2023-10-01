query GetPostsAndAuthor($id:ID,$authorId:ID,$withAuthor: Boolean!){
 firstPost: post (id:$id) {
         __typename
   ...postDetails
  }

  secondPost: post(id:$id,authorId:$authorId, withAuthor:$withAuthor ){
   ...postDetails
      __typename
    author @skip(if:$withAuthor ) {
         __typename
      id
      name
      email
    }
  }
  author(id:$authorId){
    email
    name
    id
  }
}



fragment postDetails on Post {
 
  title
  description 
}

