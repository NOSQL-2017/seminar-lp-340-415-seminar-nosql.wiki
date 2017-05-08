Demo gồm 2 chức năng
* lấy tất cả document trong bảng scores
````
r.table('scores').run(conn, function(err, cursor) {
        if (err) throw err;
        cursor.toArray(function(err, result) {
            if (err) throw err;
            console.log(JSON.stringify(result, null, 2));
        });
    })
````
* Nếu cơ sở dữ liệu được cập nhật thì sẽ in ra thay đổi
````
r.table('scores').changes().run(conn, function(err, cursor) {
        if (err) throw err;
        cursor.each(function(err, row) {
            if (err) throw err;
            console.log(JSON.stringify(row, null, 2));
        });
    });
```` 