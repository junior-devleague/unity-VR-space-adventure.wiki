```
using UnityEngine;
using System.Collections;

public class DestroyBullet : MonoBehaviour {

	public float bulletLife = 3f; // life will be 3 seconds

	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {

		bulletLife -= Time.deltaTime;
		if (bulletLife <= 0f) {
			Destroy (gameObject); // Will destroy bullet when time reaches 0.
		}
	}
}
```