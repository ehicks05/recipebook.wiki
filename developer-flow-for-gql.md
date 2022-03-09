Here's the graphql dev flow I'm used to. It may be overkill for recipebook, hell at this point gql in general is probably overkill. But if the goal is get pro experience with gql, I think recreating this flow could be useful. It has a learning curve to set up and use, but after that not much maintenance, at least that's my experience.

1. Write TS code with the nexus library that defines the gql schema. Here's an example gql object, inputObject, and mutation being defined. Comes from https://github.com/ehicks05/arc-backend/blob/master/src/api/Comment.js. This step is a bit more up in the air because when I originally wrote the code, there was supposed to be a lot of syntax sugar coming from the nexus-prisma, but I think it was like half baked as of a year ago.

```
module.exports.Comment = objectType({
  name: Comment.$name,
  description: Comment.$description,
  definition(t) {
    t.field(Comment.id);
    t.field(Comment.content);
    t.field(Comment.deleted);
    t.field(Comment.level);
    t.field(Comment.author);
    t.string("authorId");
	...more stuff I'm leaving out
  },
});

module.exports.createCommentInput = inputObjectType({
  name: "createCommentInput",
  definition(t) {
    t.nonNull.string("postId");
    t.string("parentCommentId");
    t.int("level");
    t.string("content");
  },
});

module.exports.createComment = mutationField("createComment", {
  type: "Comment",
  args: { input: this.createCommentInput },
  resolve(_, args, ctx) {
    const authorId = ctx.user?.id;
    if (!authorId) throw new Error("Author is required");

    const { postId, parentCommentId, level, content } = args.input;
    const data = {
      author: { connect: { id: authorId } },
      post: { connect: { id: postId } },
      parentComment: parentCommentId
        ? { connect: { id: parentCommentId } }
        : undefined,
      level,
      content,
    };
    return ctx.prisma.comment.create({ data });
  },
});
```

2. Use ts-node-dev because it restarts your backend on every save. This will cause the actual graphql schema file to be generated from your nexus definitions. So as soon as you save, your gql schema is generated and it is available for being introspected at /graphql or something like that.

3. On the FE, you just write straight up gql for your queries. Example from https://github.com/ehicks05/arc-frontend/blob/master/src/queries/comments.graphql:

```
fragment CommentFragment on Comment {
  id
  postId
  content
  deleted
  level
  createdAt
  updatedAt
  authorId
  parentCommentId
  score
  netVotes
  userVote {
    direction
  }
}

mutation createComment($input: createCommentInput) {
  createComment(input: $input) {
    ...CommentFragment
  }
}
```

4. on FE, run npm run generate. This does a few things. First, it introspects your locally running BE to see what the overall gql schema is. I think it then generates typing information for the FE. Then it takes the FE gql queries you wrote, like in step 3, and generates apollo hooks.

5. Then in your components you can write lovely queries like this from https://github.com/ehicks05/arc-frontend/blob/b4f400beffac7e88242e76cb35078a09f1f11ad4/src/components/CommentCreateForm.js:

```
    await createComment({
      variables: {
        input: {
          postId,
          parentCommentId: parentComment?.id,
          level:
            parentComment?.level === undefined ? 0 : parentComment.level + 1,
          content,
        },
      },
    });
```