	for(i=0; i<1000000; i++){
	db.users.insert(
			{
				"i":i,
				"username":"user"+i,
				"age":Math.floor(Math.random()*120),
				"created":new Date()
			}
		);
	}

	{
        "_id" : ObjectId("59635b0721a2737999caf5a7"),
        "i" : 0,
        "username" : "user0",
        "age" : 4,
        "created" : ISODate("2017-07-10T10:46:31.089Z")
	}

## mongodb的查询操作
	db.users.find({query})
------------------------
### 查询条件 $lt $lte $gt $gte $ne
	db.users.find({"age":{"$gte":18,"$lte":30}})
	db.users.find({"username":{"$ne":"user20"}})
----------------------
### $or  $in
	db.users.find({"age":{"$in":[20,30,40]}})
	db.users.find({"$or":[{"age":20},{"username":"user20"}]})
-------------------------
### $not  $mod
	db.users.find({"age":{"$mod":[5,1]}})
---------------------------	
### 数组操作 $all
	db.food.insert({"_id":1,"fruit":["apple","banana","peach"]})
	db.food.insert({"_id":2,"fruit":["apple","kumquat","orange"]})
	db.food.insert({"_id":3,"fruit":["apple","banana","cherry"]})
	
	db.food.find({"fruit":{"$all":["apple","banana"]}})
-----------------------------	
### $slice 限制数目
	db.food.find({"_id":1},{"fruit":{"$slice":-1}})
-------------------------------
## $where 查询 
	略
------------------------------
## limit sort skip
	db.users.find().limit(3)
	db.users.find().sort({age:-1,username:1})
	