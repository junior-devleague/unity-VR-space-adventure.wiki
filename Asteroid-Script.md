```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class Asteroid : MonoBehaviour {
	
	public int health = 3; // initial health of asteroid
	public float rotatingSpeed = 15f;
	public float speed;

	// Use this for initialization
	void Start () {
		
	}
	
	// Update is called once per frame
	void Update () {

		// Forward movement for asteroid
		transform.position += transform.forward * speed * Time.deltaTime;

		// Handles rotation on Y axis for asteroid
		transform.localEulerAngles = new Vector3 (
			0,
			transform.localEulerAngles.y + rotatingSpeed * Time.deltaTime,
			0
		);
	}

	// Logic for when bullet hits asteroid
	void OnTriggerEnter(Collider OtherCollider) {
		
		if (OtherCollider.GetComponent<Bullet> () != null) {
			health--;
  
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