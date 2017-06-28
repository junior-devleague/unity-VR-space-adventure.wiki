```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class Asteroid : MonoBehaviour {
	
	public int health = 3; // Initial health of asteroid.
	public float rotatingSpeed = 15f; // Rotation speed of asteroid.
	public float speed; // Speed variable to be set by user.

	// Use this for initialization
	void Start () {
		
	}
	
	// Update is called once per frame
	void Update () {

		// Forward movement for asteroid
		transform.position += transform.forward * speed * Time.deltaTime;

		// EulerAngles handles rotation for XYZ axis. This will just rotate asteroid on Y axis.
		transform.localEulerAngles = new Vector3 (
			0,
			transform.localEulerAngles.y + rotatingSpeed * Time.deltaTime,
			0
		);
	}

	// Logic for when bullet hits asteroid
	void OnTriggerEnter(Collider OtherCollider) {
		
		if (OtherCollider.GetComponent<Bullet> () != null) {
			health--; // Decrease health of asteroid.
  
			// Destroy Bullet
			Destroy (OtherCollider.gameObject);

			// Destroy asteroid when health = 0
			if (health == 0) {
				Destroy (gameObject);
			}

                 // If asteroid hits spaceship, load current scene aka restart game
		} else if (OtherCollider.GetComponent<SpaceShip> () != null) {
			SceneManager.LoadScene (SceneManager.GetActiveScene().name);
		}
	}

}
```