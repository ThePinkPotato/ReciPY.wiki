# ReciPY

ReciPY is a tool that lets you script recipe changes for datapacks.

### Installation
To install ReciPY, place the events.py file in any folder, and then create a new python file with the following code
```
from events import Datapackinator 
pack = Datapackinator(name, namespace, description, delete)
```
The arguments of `Datapackinator` are:
- `name`: What you want the datapack folder to be named
- `namespace`: The namespace you want your files to generate in
- `description`: The description in `pack.mcmeta`
- `delete`: Whether you want ReciPY to automatically delete files and regenerate the datapack every time your script is ran.

### Usage
To generate your datapack, simply run the python file you are scripting in, and the datpack will be output in the same folder as the `events.py` file. Changing your script should change your datapack files automatically when you run the program again.

### Roadmap
- Tag manipulation
- Modded recipes
- Loot tables