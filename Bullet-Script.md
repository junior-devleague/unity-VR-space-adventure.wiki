```
using UnityEngine;
using System.Collections;

public class Bullet : MonoBehaviour {

	public float speed = 7.5f; // Speed of bullet
	public Vector3 direction; // takes in 3 parameters from position XYZ

	// Use this for initialization
	void Start () {

	}

	// Update is called once per frame
	void Update () {
		
		transform.position += direction * speed * Time.deltaTime;
	}
}
```
