# Enemy Manager
The purpose of this script is to ensure only a certain amount of enemies can be attacking the player at a single time. This is done through an "Attack Token" system.


# Token System:
The amount of tokens can be set in the inspector, it dictates how many enemies can attack the player simulatneously
` void RequestAttack()
    {
        if (enemyManager.RequestToken())
        {
            Attack();
        }
}`
When an enemy wants to attack, they have to request a token, if the Manager has given out all attack tokens, then the enemy cannot attack and must wait until there is a token available.


# Enemy Behavior
In order to attack, enemies must first request a token from the Enemy Manager, this is done via the function RequestToken(). The enemy manager can be found with `GameObject.FindWithTag("EnemyManager").GetComponent<EnemyManager>();`.
![image](https://github.com/johntasty/GDD-Minor/assets/94906020/189ea7af-44c1-4bf8-9cb2-0cf9bc9075f7)

Once the enemy is done attacking, they must return the token so that another enemy can attack again. Preferably after a short delay, this can be done by calling the ReturnToken() function.
![image](https://github.com/johntasty/GDD-Minor/assets/94906020/b6852f03-ba3b-42e7-b59a-3a6bce6173fb)


This will ensure we can easily control the difficulty and ensure the player is not overwhelmed

-Peter