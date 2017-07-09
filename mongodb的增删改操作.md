## 插入与保存
	db.foo.insert({"bar":"baz"})
### 批量插入
	db.foo.insert([{"_id":0},{"_id":1},{"_id":2}])
## 删除文档
	db.foo.drop() //删除文档
	db.foo.remove({"query":xxx}) //删除一条
## 更新文档
### 文档替换
	db.users.insert({
		"name":"tom",
		"friends":32,
		"enemies":2
	})
	var tom = db.users.findOne({"name":""tom})
	tom.username = tom.name
	delete tom.friends
	db.users.update({"name":"tom"},tom)
### 使用修改器
	//$set 添加键 修改键值 修改键的类型 
	//$unset 删除键
	db.users.update({query},{"$set/$unset":{filed}})
	
	//$inc 增加数值number
	db.users.update({query},{"$inc":{filed:number}})
	
	//$push 末尾增加元素
	//$each
	//$slice 固定添加数组长度 只能是负值
	//$sort 排序
	db.users.update({query},{"$push":{filed}})
	db.unset.update({query},{
		"$push":{filed:{
			"$each":[fileds],
			"$slice":-10,
			"$sort":{filed:-1}
			}}
		})
	
	//$addToSet 不重复添加元素
	db.users.update({query},
		{"$addToSet":{
			filed:{"$each":
				[fileds]
			}
		}})
	
	//$pop 从末尾或头部删除元素
	db.users.update({"$pop":{"key":-1/1}})	
	
	//$pull 将所有匹配的元素删掉
	db.users.update({},{"$pull":{filed}})
	
	//upsert 查询文档没有则创建
	db.users.update({query},{filed},true/false)
	
	//更新多个文档，默认情况下只有匹配条件的第一个文档被更新，这个可以更新多个匹配的文档
	db.users.update({query},{filed},true/false,true/false)
	
	