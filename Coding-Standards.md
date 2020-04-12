## Naming
`public class Enemy`
Class names are written with a capital.
`public class EnemyShip`
If the class name is multiple words, use PascalCasing. Prevent the word script in the name.

## Variables
`private float _speed`
Private variables start with an underscore. And is written lowercase.  
`public float movementSpeed`
Public variables are written camelCase when they consist of multiple words.
`public const string PLAYER = “Player”`
Constants are written with capital letters.

## Functions / Methods
`Shoot();`
The name of the function starts with a capital (when working in Unity).
`ShootFast()`
If the method name is multiple words, use PascalCasing.
`Reload();`
Name the method name as a verb.



## Declaration
Declare variables at the start of a block. This keeps your code clear and readable.
Declare one variable per line. This way you can comment per line

`public void MyFunction()`
`{`
    `int myInt;`
    `float myFloat; //some extra info`
    `if (condition)`
    `{`
        `int anotherInt;`
        `…`
    `}`
`}`

Use References
Use local variables to create reference to complex object naming. This increases the readability of your code.

`Bullet bullet;`
`int l = towers.length;`
`for(var i : uint = 0; i < l ; i++)`
`{`
    `bullet = gameTower[i].bullet[j];`
    `if(bullet.x > stageWidth || bullet.y > stageHeight )`
    `{`
        `DoStuff();`
    `}`
`}`


## if, if-else, if-else-if-else statements
The if, if-else, has the following form.
`if (condition)`
`{`
    `statements;`
`}`

`if (condition)`
`{`
    `statements;`
`}`
`else`
`{`
    `statements;`
`}`

`if (condition)`
`{`
    `statements;`
`}`
`else if (condition)`
`{`
    `statements;`
`}`
`else if (condition)`
`{`
    `statements;`
`}`

## for statements
For statements have the following form
`for (initialization; condition; update)`
`{`
    `statements;`
`}`

Use short variable names in the loop, this increases performance.
Declare the length of the loop before the loop. This increases performance. Otherwise, the length of the loop has the be calculated every iteration.
`float l = enemies.length;`
`for (int i = 0; i < l; i++)`
`{`
    `statement;`
`}`
