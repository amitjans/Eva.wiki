# What's are Listening Filters?
# Adding a new filter?

```javascript
module.exports = {
    Numero: function (value) {
        let result = [];
        value.split(' ').forEach(element => {
            if (/^[\d]+$/.test(element)) {
                result.push(element);
            }
        });
        return result;
    }
};
```