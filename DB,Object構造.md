### ドット絵のオブジェクト構造
```ts
{
  id: '登録自他順番の番号',
  name: 'ドット絵の名前',
  dots: [
    // 横方向に対する配列
    [
       {
         x: 1, // 横方向の位置
         // 色のステータス,
         // 0:その色を割当てない,1：その色を割り当てる
         color: {
           red: '0 or 1',
           green: '0 or 1',
           bule: '0 or 1'
         }
       }
       ...(合計で32個存在する)
    ]
    ...(合計で32個存在する)
  ]
}
```

# BD構造
## MySQL
### templatePixelArt(テンプレートのドット絵)
| カラム名 | 型 | primary | option | not null | description |
----| ---- | ---- | ---- | ---- | ---- |
| id | int | ○ | auto_increment | ○ | ID |
| name | varchar(255) |  | unique | ○ | ドット絵の名前 |
| dotsId | varchar(255) |  | unique | ○ | Dotsドキュメントの_id |
| create_at | date |  |  | ○ | 作成日時 |
| update_at | date |  |  | ○ | 更新日時 |

## MongoDB
### dots(ドット絵の構造)
```ts
{
  _id:'ID',
  dots: [
    // 横方向に対する配列
    [
       {
         x: 1, // 横方向の位置
         // 色のステータス,
         // 0:その色を割当てない,1：その色を割り当てる
         color: {
           red: "0 or 1",
           green: "0 or 1",
           bule: "0 or 1"
         }
       }
       ...(合計で32個存在する)
    ]
    ...(合計で32個存在する)
  ] 
}
```