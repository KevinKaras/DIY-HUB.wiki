# Database Schema

![](https://github.com/KevinKaras/CapstoneProject/blob/main/images/05c78344a77b3ee238a45fb8569d5c93.png)

## Users
| column name    | type    | details               |
|----------------|---------|-----------------------|
| id             | integer | not null, primary key |
| name           | string  | not null              |
| email          | string  | not null              |
| hashedPassword | string  | not null              |

## Posts 
| column name  | type    | details               |
|--------------|---------|-----------------------|
| id           | integer | not null, primary key |
| title        | string  | not null              |
| userId       | integer | not null, foreign key |
| instructions | string  | not null              |

`Post` Belong to `Users` 

`Posts` Has Many `Comments`

## Photos
| column name | type    | details               |
|-------------|---------|-----------------------|
| id          | integer | not null, primary key |
| userId      | integer | not null, foreign key |
| postId      | integer | not null, foreign key |
| imageURL    | string  | not null              |

`Photo's` Has Many `Users`
 
`Photo's` Has Many `Posts`

## Likes
| column name | type    | details               |
|-------------|---------|-----------------------|
| id          | integer | not null, primary key |
| userId      | integer | not null, foreign key |
| postId      | integer | not null, foreign key |

`Like's` Belong to `Users`

`Like's` Belong to `Posts`

## Comments
| column name | type    | details               |
|-------------|---------|-----------------------|
| id          | integer | not null, primary key |
| userId      | integer | not null, foreign key |
| postId      | integer | not null, foreign key |

`Comments` Belong to `Users`

`Comments` Belong to `Posts`

## Associations
* userId references Users table
* postId references Posts table