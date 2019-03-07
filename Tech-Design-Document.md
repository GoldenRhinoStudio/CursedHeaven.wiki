# Content of the section
* [Working guidelines](#working-guidelines)
    * [List of the GDD features](#list-of-the-GDD-features)
    * [Technical goals](#technical-goals) 
    * [Technical risks](#technical-risks)
    * [Code style guidelines](#code-style-guidelines)
        * [Naming](#naming)
        * [Variables](#variables)
        * [Loops](#loops)
        * [Conditionals](#conditionals)
        * [Classes and structs](#classes-and-structs)
        * [XML files](#XML-files)
    * [UML](#uml)
    * [Branching policy](#branching-policy)
    * [Performance budgets](#performance-budgets)
    * [Version list](#version-list)
    * [Build delivery method](#build-delivery-method)
    * [Game logic & AI](#game-logic-and-artificial-intelligence)
* [Tool usage](#tool-usage)
    * [External libraries](#external-libraries)
* [Delivery platform](#delivery-platform)
    * [Target hardware](#target-hardware)
    * [Target software](#target-software)

# Working guidelines

## List of the GDD features

## Technical goals
* Dungeon exploration.
* Movement in eight directions.
* Possibility to choose between four totally different characters.
* Four unique boss combats.

## Technical risks

## Code style guidelines
In order to have an organized and homogeneous code we will follow these guidelines when we are coding our game.

### Naming
* All the code must be in English.
* Defines must be in uppercase: `#define GRAVITY 9.81f`.
* Function names will be compound and as most self-explanatory and short as possible. They will start in lowercase and the first letter of each word will be a capital letter:

        moveThePositionOfThePlayer()         <-- Bad function name
        updatePlayerPosition()               <-- Good function name

* The name of an enum and the elements inside it must be in uppercase. Besides, each element of the enum must go in a different line:

        enum DIRECTIONS {
        UP,
        DOWN,
        RIGHT,
        LEFT 
        };

* There will be used whitespaces between operators, outside parentheses and brackets and between names, signs, and initialization of variables: `return (a + b) * c` is a lot better than `return(a+b)*c`.
* The star (`*`) of the pointers must be near the variable type instead of near the name: `float* var` rather than `float *var`.

### Variables
* We want no magic numbers in our code: something like `int life = 300` is not allowed.
* Pointers must be initialized to `nullptr`: `Collider* playerCollider = nullptr`.
* Floats must be initialized to `0.0f`: `float speed = 0.0f`.
* Integers must be initialized to `0`: `int = 0`.
* Bools must be initialized to `true`or `false`: `bool isAlive = true`.

### Loops
* We will not use `do-while` loops.
* If we are using implementing a typical `for` that uses numbers, the iterator variable will be called `i`. If there are nested loops they will be called `j` and `k`:

        for(int i = 0; i < MAX_1; ++i){
            for(int j = 0; j < MAX_2; ++j){
                for(int j = 0; j < MAX_3; ++j){

                    // Code

                }
            }
        }

### Conditionals
* We will not use `condition ? true : false` conditionals.
* Avoid operators in the conditions: `if(condition){}` rather than `if(condition == true){}`.
* Avoid the scopes `{}` when they are not necessary:

        if(condition)                                       if(condition) {
            function1();                                        function1();
        else                      is preferred to           }
            function2();                                    else {    
                                                                function2();
                                                            }

* The conditional and the code inside it will be in different lines unless it is a very simple function:

        if(condition) doSomething();   <-- Not easy to read
        
        if(condition)
            doSomething();             <-- Easy to read

* If there are a lot conditions inside a conditional they will be divided in different lines by intuitive blocks that facilitate their readability:

        if ((x >= 0 && x <= MAX_X) ||
        (y >= 0 && y <= MAX_Y))

### Classes & structs

### XML files
* Booleans must be either `true` or `false` instead of using `1` and `0`.
* Animations will follow this hierarchy:

        <idle loop="true" speed="15.0f">
          <animation x="2" y="184" w="22" h="25"/>
          <animation x="33" y="184" w="24" h="25"/>
          <animation x="65" y="184" w="24" h="25"/>
          <animation x="97" y="184" w="24" h="25"/>
          <animation x="130" y="184" w="22" h="25"/>
          <animation x="163" y="184" w="21" h="25"/>
        </idle>

## UML

## Branching policy

## Performance Budgets
Our game will run at 60 frames per second.

## Version list

        Version v0.1                       Version v0.2 
        asdfasdf                           asdfasdf

        Version v0.3                       Version v0.4 
        asdfasdf                           asdfasdf
  
        Version v0.5                       Version v0.6 
        asdfasdf                           asdfasdf

        Version v0.7                       Version v0.8 
        asdfasdf                           asdfasdf

        Version v0.9                       Version v1.0
                                           Game polishing
                                           Bug fixing

## Build delivery method
To deliver the builds we will use [AppVeyor](https://www.appveyor.com/). AppVeyor is an application which drafts a new release every time a member of the time makes a commit. Linking this app with the Development branch we are going to have a new release every time a feature is implemented.

As it is specified in the Production Plan document, we are going to make a release each week on Sundays. This release will be delivered by our member in charge of the QA, Òscar Faura. 

# Tool usage
We will use Visual Studio Community 2017 `v15.9.7` to develop our game and Tiled to create all the maps of the levels. Besides, we will use Brofiler to check the performance of our game.

## External libraries
## Details about the 3D objects, terrain and scene management
## Collision detection, physics, and interaction
## Game logic and artificial intelligence

# Delivery platform
The platforms for which the game will be delivered will be the computers of the UPC's CITM Campus.

## Target hardware
| Platform hardware |  Requirements  |
|-------------------|:--------------:|
| CPU |  Intel Core i7-3770QM @ 3.40GHz  |
| GPU |  NVIDIA Quadro 600  |
| RAM |  8192MB  |
| Free disk space |  200MB  |
| Peripherals | Mouse, keyboard & headphones/speakers |

## Target software
|  Software |  Requirements |
|-----------|:-------------:|
| OS |  Windows 10 Pro |
| Direct X | Version 12 |

<div align="center"><a href="https://github.com/GoldenRhinoStudio/CursedHeaven/wiki/Art-Bible" alt="< Previous")> < Previous</a> | <a href="#content-of-the-section" alt="Top")> Top</a> | <a href="https://github.com/GoldenRhinoStudio/CursedHeaven/wiki/QA-Plan" alt="Next >")> Next ></a> </div>