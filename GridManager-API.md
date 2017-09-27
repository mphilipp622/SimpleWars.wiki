GridManager is a public static class that any script in the game can access. Units and buildings will both need to access data from GridManager. The following are the available variables and functions in GridManager.

* [Get Grid Positions](#positions)

##  Grid Positions<a name="positions"></a>
### Implementation
	public class GridManager : MonoBehaviour
	{
	
		Tile[,] _tiles;
		
		public Tile[,] tiles
		{ 
			// C# property. get allows us to keep from modifying the variable _gridPosition directly. Instead, we can only 
			// get data from it. We can also check whether the 2D array exists or not whenever we call gridPosition
			get
			{
				return _tiles;
			}
		}
	}

### Usage
    transform.position = GridManager.gridMan.tiles[5, 6].position; // sets this transform position to grid position (5, 6)

## Tile Class
Early version of Class Diagram for Tile class
![](https://lh4.googleusercontent.com/P-u_1eG9O-y68ubmTcdOcMJcZuD7SydEoIiEIs8EitCWY8EOGzczVYuFChvE9fTGxoptI65CwgoRRNY=w1920-h950-rw)