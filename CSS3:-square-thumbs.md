    .thumbnail-square {
        position: relative; 
        display: inline-block;
        background-color: white;
        background-size: cover;
        background-position: center;
        min-width: 160px;
        width: 25%; 
        padding: 0px;
        margin: 0px;
        overflow: hidden;
    }
    .thumbnail-square:before {
        content: "";
        display: block;
        padding-top: 100%;
    }