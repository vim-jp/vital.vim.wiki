```vim
*V に対してモジュールを展開する
 
1．V にモジュールを展開する
call V.load("Data.List")
call V.Data.List.f()
 
 
2．複数のモジュールを展開する
call V.load("Data.List", "Data.OrderedSet")
call V.Data.List.fold(...)
call V.Data.OrderedSet.has(...)
 
 
3．名前を指定してモジュールを展開する
call V.load({"Data.List" : "DL"})
call V.DL.fold(...)
 
 
4．複数のモジュールを名前を指定して展開する
call V.load({"Data.List" : "DL", "Data.OrderedSet" : "DO"})
call V.DL.fold(...)
call V.DO.has(...)
 
 
5．V に直接モジュールを展開する
call V.load({"Data.List" : ""})
call V.fold(...)
 
 
*外部の辞書に対してモジュールを展開する
 
1．モジュールの辞書を返す
 
let M = V.import("Data.List")
call M.fold(...)
 
 
2．辞書にモジュールの機能を展開する
 
let M = {}
call V.import("Data.List", M)
call M.fold(...)
 
 
*その他、いろいろな使い方
 
 
call V.load("Data.List", { "Data.OrderedSet" : "DL"})
call V.Data.List.fold(...)
call V.DO.has(...)
 
 
call V.load({"Data.List" : "DL"}, { "Data.OrderedSet" : "DO"})
call V.DL.fold(...)
call V.DO.has(...)
 
 
call V.load({"Data.List" : "DL"}, { "Data.OrderedSet" : ""})
call V.DL.fold(...)
call V.has(...)
 
 
call V.load({"Data.List" : ""}, { "Data.OrderedSet" : ""})
call V.fold(...)
call V.has(...)
 
 
call V.import("Data.List", V)
call V.fold(...)
 
 
let M = {}
call V.import("Data.List", M)
call V.import("Data.OrderedSet", M)
call M.fold(...)
call M.has(...)
 ```