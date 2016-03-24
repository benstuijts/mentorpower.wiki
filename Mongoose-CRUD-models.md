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

    articleSchema.statics = {
        $count: function(cb) {
            this.count({}, function(error, count){
                if(error) return cb(true, null);
                cb(false, count);
            });
        },
        $create: function() {},
        $read: function() {},
        $update: function() {},
        $delete: function() {}
    };

### Pattern:

    Article.$count(function(error, count){
        if(error) { return false; }
        console.log(count);
    });


