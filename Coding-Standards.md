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
```
public void MyFunction()
{
    int myInt;
    float myFloat; //some extra info
    if (condition)
    {
        int anotherInt;
        …
    }
}
```
### Use References
Use local variables to create a reference to complex object naming. This increases the readability of your code.
```
Bullet bullet;
int l = towers.length;
for(var i : uint = 0; i < l ; i++)
{
    bullet = gameTower[i].bullet[j];
    if(bullet.x > stageWidth || bullet.y > stageHeight )
    {
        DoStuff();
    }
}
```

### if, if-else, if-else-if-else statements
The if, if-else, has the following form.
```
if (condition)
{
    statements;
}
```
```
if (condition)
{
    statements;
}
else
{
    statements;
}
```
```
if (condition)
{
    statements;
}
else if (condition)
{
    statements;
}
else if (condition)
{
    statements;
}
```
### for statements
For statements have the following form
```
for (initialization; condition; update)
{
    statements;
}
```

Use short variable names in the loop, this increases performance.
Declare the length of the loop before the loop. This increases performance. Otherwise, the length of the loop has the be calculated every iteration.

```
float l = enemies.length;
for (int i = 0; i < l; i++) {
    statement;
}
```
## Single Responsability Principle.
Each and every class should have one and only one responsibility. It may inherit and call on other classes but it should not do anything else but what the class implies. The only time this rule does not apply is when you have a local class that is called on only from the parent class.
_**Class name : World.cs**_
```
class Hello
{
    public Hello () {}
}
public class World
{
    private Hello = new Hello();
}
```
## KISS - Keep It Simple, Stupid
Your code should be neat, concise and to the point. Refactored once when developed, and refactored again before committing to your branch. Your pull request should not be approved if the code is over complicated or more complex than it should be. Think to yourself **_is this the best possible way for the code to be designed_**. Development is 90% sitting and thinking on how to do something and 10% writing it up.

## Use and calling of components and scripts.
We want to reduce the amount of time we spend configuring changes therefore you should always reference an object form the start method
```
private GameObject hello;

private void Start(){

    // For Scripts And GameObjects with Assigned Scripts.
    hello = FindObjectOfType<T>();

    // For GameObjects Without Scripts.
    hello = GameObject.Find("ObjectName");

    // If your code is getting a component that is located on the same gameObject use `this`.
    hello = this.GetComponent(T t);

}
```
If you are attachinh an object from the insepector you should add a comment on its declaration.
```
public class Hello : Monobehaviour {
    public GameObject a; // This gameobject needs to be created if not in scene.
    public GameObject b; // This gameobject needs to be created if not in scene.
}