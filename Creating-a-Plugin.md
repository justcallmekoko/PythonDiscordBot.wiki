To create a plugin, there are a list of requirements that must be met in order for the plugin to be imported properly into the main app.
## Environment Requirements
- The plugin must follow the naming convention `plugin_<name of plugin>.py`
- The plugin filename must use `_` in place of spaces
- The plugin class must follow a similar naming convention as the filename except camel case instead of snake case
  - `plugin_test_plugin.py` > `class TestPlugin():`
- The plugin must be placed in the plugin directory

## Required Class Data Structure
Plugins must contain the following data members and member functions
| **Member** | **Description** |
| ---------- | --------------- |
| `name` | The name of the plugin as well as the command syntax |
| `desc` | The description/purpose of the command |
| `synt` | The syntax/usage including available arguments of the command |
| `looping` | Boolean to allow the plugin to track whether or not it is currently looping |
| `group` | The discord role required in order to run the plugin |
| `admin` | Boolean specifying whether or not discord admin privs are required to run the plugin |
| `cheer` | Needs to be deprecated |
| `cat` | Category of the plugin |
| `is_service` | Boolean to define whether or not the plugin is a service |
| `client` | Stores the client object of the discord bot itself |
| `def __init__(self, client = None):` | Well...you know |
| `def checkCat(self, check_cat):` | Needs to be deprecated |
| `def checkBits(self, bits):` | Needs to be deprecated |
| `async def runCheer(self, user, amount): ` | Needs to be deprecated |
| `async def run(self, message, obj_list):` | The main logic of the plugin |
| `async def stop(self, message):` | If the plugin is a service, this is called to stop it |

## Example of a basic plugin
This assumes the filename of the plugin is `plugin_template.py`

```Python
import os
import json
from dotenv import load_dotenv
from discord.ext.tasks import loop
from requests import get

class Template():
	# To use the plugin, a user would type "!template"
	name = '!template'

	desc = 'This does nothing. Developer only'

	# Since there are no arguments available, the syntax would only be the command itself
	synt = '!template'

	looping = False

	# A user must be in the Discord role "Owner" to use this plugin
	group = 'Owner'

	admin = False
	
	cheer = -1
	
	cat = 'admin'
	
	# This plugin will not be available to loop as a service
	is_service = False

	client = None

	def __init__(self, client = None):
		self.client = client

	def checkCat(self, check_cat):
		if self.cat == check_cat:
			return True
		else:
			return False
	
	def checkBits(self, bits):
		return False
	
	async def runCheer(self, user, amount):
		return

	async def run(self, message, obj_list):
		return

	async def stop(self, message):
		self.looping = False
```