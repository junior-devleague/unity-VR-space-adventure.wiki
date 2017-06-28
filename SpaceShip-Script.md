```
using UnityEngine;
using System.Collections;

public class SpaceShip : MonoBehaviour {

	// public float speed = 4.5f; // only for desktop not mobile
	public float shootingCoolDown = 0.5f; // .5 second delay between shooting bullets.
	public GameObject bulletPrefab; // Will store reference to our Bullet prefab.
	public GameObject bulletOrigin; // Store reference to BulletOrigin object.

	private float shootingTimer;

	// Use this for initialization
	void Start () {

	}

	// Update is called once per frame
	void Update () {

		// Decrease shooting timer
		shootingTimer -= Time.deltaTime;

		// Movement logic
		// transform.position += transform.forward * speed * Time.deltaTime;

		// Aiming logic
		RaycastHit hit;

		if (Physics.Raycast(transform.position, transform.forward, out hit)) {
			if (hit.transform.tag == "Target" && shootingTimer <= 0f) {
				shootingTimer = shootingCooldown;

                                // bulletObject will now store an instance of the bullet prefab.
				GameObject bulletObject = Instantiate (bulletPrefab);
                                
                                // Transforms bulletObject Position.
				bulletObject.transform.position = bulletOrigin.transform.position;

                                // Reference to our Bullet prefab stored in bullet variable.
				Bullet bullet = bulletObject.GetComponent<Bullet> ();
				bullet.direction = (hit.transform.position - bulletObject.transform.position).normalized;
			}
		}
	}
}
```