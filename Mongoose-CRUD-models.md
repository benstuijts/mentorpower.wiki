    const mongoose    = require('mongoose');

    var articleSchema = mongoose.Schema({
        title: String,
        subtitle: String,
        slug: String,
        tags: String,
        author: String,
        image: String,
        body: String,
        views: {type: Number, default: 0},
        published: {type: Boolean, default: false}
    });

### Pattern:

    Article.$count(function(error, count){
        if(error) { return false; }
        console.log(count);
    });


