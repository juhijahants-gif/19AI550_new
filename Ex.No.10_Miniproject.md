# Ex.No: 10  Implementation of 2D/3D game in Unity 
### DATE:03-12-2026                                                                           
### REGISTER NUMBER : 212225100020
## AIM
To develop a 3D survival game named **Neon Survivor** using Unity with player movement, jumping, enemy AI, obstacle avoidance, health management, coin collection, score tracking, game-over and restart functionality.

## SOFTWARE REQUIREMENTS
- Unity 3D
- Visual Studio / Visual Studio Code
- C# Programming Language
- TextMeshPro

## AI TECHNOLOGY USED
**Rule-Based AI with Obstacle Avoidance**

The enemy follows the player using position-based direction calculation. It detects obstacles using Raycasting and changes its direction to avoid collisions.

## ALGORITHM
1. Create a 3D Unity project.
2. Design the game arena using 3D objects.
3. Create the Player with Rigidbody and Collider components.
4. Implement player movement using WASD or arrow keys.
5. Implement jumping using the Space key.
6. Create an enemy that follows the player.
7. Implement obstacle detection and avoidance using Raycasting.
8. Implement player health management.
9. Reduce player health when colliding with enemies or obstacles.
10. Create coins and implement coin collection.
11. Update the score whenever a coin is collected.
12. Display YOU WIN when the target score is reached.
13. Display YOU LOST when player health becomes zero.
14. Add a Restart button to reload the game scene.
15. Run and test the game.

---

# PROGRAM

## 1. PlayerController.cs

```csharp
using UnityEngine;

[RequireComponent(typeof(Rigidbody))]
[RequireComponent(typeof(BoxCollider))]
public class PlayerController : MonoBehaviour
{
    [Header("Movement")]
    public float moveSpeed = 8f;

    [Header("Jump")]
    public float jumpForce = 6f;

    private Rigidbody rb;
    private Vector3 movement;
    private bool isGrounded;

    void Awake()
    {
        rb = GetComponent<Rigidbody>();
    }

    void Start()
    {
        isGrounded = false;
    }

    void Update()
    {
        movement.x = Input.GetAxisRaw("Horizontal");
        movement.z = Input.GetAxisRaw("Vertical");
        movement.y = 0f;

        movement = Vector3.ClampMagnitude(movement, 1f);

        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            isGrounded = false;

            rb.AddForce(
                Vector3.up * jumpForce,
                ForceMode.Impulse
            );
        }
    }

    void FixedUpdate()
    {
        Vector3 nextPosition =
            rb.position +
            movement * moveSpeed * Time.fixedDeltaTime;

        nextPosition.x = Mathf.Clamp(nextPosition.x, -13.5f, 13.5f);
        nextPosition.z = Mathf.Clamp(nextPosition.z, -13.5f, 13.5f);

        rb.MovePosition(nextPosition);
    }

    void OnCollisionEnter(Collision collision)
    {
        CheckGround(collision);
    }

    void OnCollisionStay(Collision collision)
    {
        CheckGround(collision);
    }

    void CheckGround(Collision collision)
    {
        if (collision.gameObject.CompareTag("Ground"))
        {
            foreach (ContactPoint contact in collision.contacts)
            {
                if (contact.normal.y > 0.5f)
                {
                    isGrounded = true;
                    break;
                }
            }
        }
    }
}
```

## 2. PlayerHealth.cs

```csharp
using UnityEngine;
using TMPro;

public class PlayerHealth : MonoBehaviour
{
    public int maxHealth = 3;
    public int currentHealth = 3;

    public TextMeshProUGUI healthText;

    private float damageCooldown = 1.2f;
    private float lastDamageTime = -10f;

    void Start()
    {
        currentHealth = maxHealth;
        UpdateHealthUI();
    }

    void OnCollisionStay(Collision collision)
    {
        if (collision.gameObject.CompareTag("Enemy") ||
            collision.gameObject.CompareTag("Obstacle"))
        {
            if (Time.time - lastDamageTime >= damageCooldown)
            {
                TakeDamage();
                lastDamageTime = Time.time;
            }
        }
    }

    void TakeDamage()
    {
        currentHealth--;

        if (currentHealth < 0)
            currentHealth = 0;

        UpdateHealthUI();

        if (currentHealth <= 0)
        {
            if (GameManager.instance != null)
            {
                GameManager.instance.GameOver();
            }
            else
            {
                Debug.LogError("GameManager instance is missing!");
            }
        }
    }

    void UpdateHealthUI()
    {
        if (healthText != null)
        {
            healthText.text = "HEALTH: " + currentHealth + " / " + maxHealth;
        }
    }
}
```

## 3. EnemyAI.cs

```csharp
using UnityEngine;

[RequireComponent(typeof(Rigidbody))]
public class EnemyAI : MonoBehaviour
{
    public Transform player;
    public float moveSpeed = 15f;
    public float arenaLimit = 13.5f;

    [Header("Obstacle Avoidance")]
    public float detectionDistance = 3f;
    public float avoidStrength = 2f;

    private Rigidbody rb;

    void Start()
    {
        rb = GetComponent<Rigidbody>();

        if (player == null)
        {
            GameObject playerObject = GameObject.Find("Player");

            if (playerObject != null)
                player = playerObject.transform;
        }
    }

    void FixedUpdate()
    {
        if (player == null) return;

        Vector3 direction = player.position - rb.position;
        direction.y = 0f;

        if (direction.magnitude <= 1.3f) return;

        direction.Normalize();

        Vector3 origin = rb.position + Vector3.up * 0.5f;

        if (Physics.Raycast(origin, direction, out RaycastHit hit,
            detectionDistance))
        {
            if (hit.transform != player &&
                !hit.transform.IsChildOf(player))
            {
                Vector3 left = Quaternion.Euler(0, -45, 0) * direction;
                Vector3 right = Quaternion.Euler(0, 45, 0) * direction;

                bool leftBlocked = Physics.Raycast(
                    origin, left, detectionDistance);

                bool rightBlocked = Physics.Raycast(
                    origin, right, detectionDistance);

                if (!leftBlocked)
                    direction = (direction + left * avoidStrength).normalized;
                else if (!rightBlocked)
                    direction = (direction + right * avoidStrength).normalized;
                else
                    direction = left;
            }
        }

        Vector3 nextPosition = rb.position +
            direction * moveSpeed * Time.fixedDeltaTime;

        nextPosition.x = Mathf.Clamp(nextPosition.x, -arenaLimit, arenaLimit);
        nextPosition.z = Mathf.Clamp(nextPosition.z, -arenaLimit, arenaLimit);
        nextPosition.y = rb.position.y;

        rb.MovePosition(nextPosition);
    }
}
```

## 4. CoinCollect.cs

```csharp
using UnityEngine;

public class CoinCollect : MonoBehaviour
{
    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            if (GameManager.instance != null)
            {
                GameManager.instance.AddScore();
            }

            Destroy(gameObject);
        }
    }
}
```

## 5. GameManager.cs

```csharp
using UnityEngine;
using TMPro;

public class GameManager : MonoBehaviour
{
    public static GameManager instance;

    [Header("Game Score")]
    public int score = 0;
    public int targetScore = 5;

    [Header("UI References")]
    public TextMeshProUGUI scoreText;
    public TextMeshProUGUI messageText;
    public GameObject restartButton;

    private bool gameEnded = false;

    void Awake()
    {
        instance = this;
        Time.timeScale = 1f;
    }

    void Start()
    {
        score = 0;
        gameEnded = false;

        UpdateScore();

        if (messageText != null)
            messageText.text = "";

        if (restartButton != null)
            restartButton.SetActive(false);
    }

    public void AddScore()
    {
        if (gameEnded) return;

        score++;

        UpdateScore();

        if (score >= targetScore)
        {
            WinGame();
        }
    }

    void UpdateScore()
    {
        if (scoreText != null)
        {
            scoreText.text = "SCORE: " + score + " / " + targetScore;
        }
    }

    public void GameOver()
    {
        if (gameEnded) return;

        gameEnded = true;

        if (messageText != null)
            messageText.text = "YOU LOST!";

        ShowRestartButton();

        Time.timeScale = 0f;
    }

    void WinGame()
    {
        if (gameEnded) return;

        gameEnded = true;

        if (messageText != null)
            messageText.text = "YOU WIN!";

        ShowRestartButton();

        Time.timeScale = 0f;
    }

    void ShowRestartButton()
    {
        if (restartButton != null)
            restartButton.SetActive(true);
    }
}
```

## 6. RestartGame.cs

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class RestartGame : MonoBehaviour
{
    public void Restart()
    {
        Time.timeScale = 1f;

        SceneManager.LoadScene(
            SceneManager.GetActiveScene().buildIndex
        );
    }
}
```

---

## OUTPUT
The Neon Survivor 3D game runs successfully with the following features:

- Player movement and jumping.
```
<img width="925" height="1010" alt="image" src="https://github.com/user-attachments/assets/55626e14-6af7-4d2b-ba50-a36f21b9da66" />

<img width="923" height="1021" alt="image" src="https://github.com/user-attachments/assets/1e5d2417-90b0-4cf3-aa79-d3958d101981" />

```
- Enemy chasing using Rule-Based AI.
```
<img width="920" height="871" alt="image" src="https://github.com/user-attachments/assets/85bd0aaf-49d7-4658-9222-22feb5265113" />

```
- Obstacle detection and avoidance.
```
<img width="885" height="825" alt="image" src="https://github.com/user-attachments/assets/e908b625-be57-4cea-85d4-224dbc94fd25" />

```
- Player health and damage system.
```
<img width="825" height="845" alt="image" src="https://github.com/user-attachments/assets/b816f4e2-6ca1-4b29-97e7-0374d6c14c5a" />

```

- Coin collection and score tracking.
 ```
 <img width="825" height="845" alt="image" src="https://github.com/user-attachments/assets/98a63610-c224-4375-8b27-5ca19c212880" />

 ```
- Win and Game Over screens.
```
<img width="933" height="886" alt="image" src="https://github.com/user-attachments/assets/f251614d-d534-47b3-9a48-8f2981009bfb" />
```
- Restart functionality.
```
<img width="837" height="865" alt="image" src="https://github.com/user-attachments/assets/dfd227ac-dbea-41b4-a198-c26894da3a5c" />
```

## RESULT
Thus, the **Neon Survivor 3D game** was implemented successfully using Unity and C# with Rule-Based AI and obstacle avoidance.
