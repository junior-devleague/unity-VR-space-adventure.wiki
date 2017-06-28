```
using UnityEngine;
using System.Collections;
using UnityEngine.SceneManagement;

public class GameController : MonoBehaviour {

	public SpaceShip Ship; // Reference to the SpaceShip object.
	public GameObject asteroidPrefab; // Variable that will be assigned the Asteroid prefab.
	public TextMesh infoText; // Reference to Text object.
	public int asteroidAmount = 10; // amount of asteroids that will spawn from prefab on game start.
	public float spawnDistance = 20f; // distance between asteroids when spawned.

        // Private variables are only accessible within the scope of this class. 
        // Cannot be changed in editor like public variables.
	private float gameTimer;
	private float gameOverTimer = 3f; 

	// Use this for initialization
	void Start () {
		
		// spawn asteroids at random angles.
		for (int i = 0; i < asteroidAmount; i++) {
			GameObject asteroidObject = Instantiate (asteroidPrefab);
                      
                        // This allows asteroids to spawn as child element of GameController object.
			asteroidObject.transform.SetParent (transform);

                        // Pick random from range of 0 - 360 degrees.
			float randomAngle = Random.Range (0, 2 * Mathf.PI);
			float randomHeightAngle = Random.Range (0, 2 * Mathf.PI);

			asteroidObject.transform.position = new Vector3 (
				Mathf.Cos(randomAngle) * spawnDistance,
				Mathf.Cos(randomHeightAngle) * spawnDistance,
				Mathf.Sin(randomAngle) * spawnDistance
			);
		}
	}

	// Update is called once per frame
	void Update () {

		// GameOver Logic

                // Counts how many asteroids their are in current game state.
		int remainingAsteroids = transform.GetComponentsInChildren<Asteroid> ().Length;
              
		bool isGameOver = (remainingAsteroids == 0);

		if (isGameOver == false) { 
			gameTimer += Time.deltaTime;

			infoText.text = "Game time: " + Mathf.Floor (gameTimer);
		} else {
			infoText.text = "You win!\nYour time: " + Mathf.Floor (gameTimer);

			gameOverTimer -= Time.deltaTime;

                        // Load game when timer runs out;
                        if (gameOverTimer <= 0f) {
 			SceneManager.LoadScene (SceneManager.GetActiveScene().name);
 		}	}
	}
}
```