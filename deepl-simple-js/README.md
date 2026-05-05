# Simple DeepL MCP server: JavaScript edition
## About
This simplified DeepL MCP server can help you learn how to build a real, functional MCP server, using a genuinely useful API. It's modeled after [the actual, real-life DeepL MCP server](https://github.com/DeepLcom/deepl-mcp-server). It's just simpler!

## Setup
### Using npm
To set up this project and install dependencies, you'll probably want to use [npm](https://www.npmjs.com/):

```bash
npm install
```

Then set your DeepL API key:

```bash
export DEEPL_API_KEY="your-deepl-api-key-here"
```

### API key
Before you use this server, you'll need a DeepL API key. You can get one from [DeepL's API page](https://www.deepl.com/pro-api).

This server expects your key to be available in an environment variable called `DEEPL_API_KEY`. You can also just define it right there in the JavaScript, though that makes it easier for others to discover. So, instead of:
```js
const deeplClient = new deepl.DeepLClient(process.env.DEEPL_API_KEY);
```

you could do
```js
const DEEPL_API_KEY = "{your API key here}"
const deeplClient = new deepl.DeepLClient(DEEPL_API_KEY);
```

## Usage
### Installing in your favorite desktop AI client
You'll probably want to install this server in your favorite local AI client, like Claude Desktop, ChatGPT for Desktop, Cursor, Windsurf, etc.
To do so, you'll want to insert something like this into the client's configuration JSON:

```json
		"deepl-simple": {
			"command": "node",
			"args": [
				"/Users/sofo/Code/mcp-workshops/deepl-simple-js/deepl-simple.js"
			],
			"env": {
				"DEEPL_API_KEY": "your-deepl-api-key-here"
			}
		}
```

## The code
### The tools
The tools progress from very simple to a slightly elaborate:

* `translate-dude()`: takes no arguments, and returns the same text every time. No API calls. Simplicity itself!
* `get-source-languages()`: retrieves the list of source languages supported by DeepL.
* `get-target-languages()`: retrieves the list of target languages supported by DeepL.
* `translate-text()`: translates text into a target language using the DeepL API. This one accepts the text to translate, the target language code, and an optional `formality` value.


### Helper functions
[The FastMCP framework](https://gofastmcp.com) lets Python programmers create an MCP server with very little code.
At press time there's no equivalent for JavaScript. Here, we use the standard MCP JavaScript client library.
So, in order to make the main code here almost as simple as we did in Python, we've included some helper functions:

* `mcpTextContentify()`: the client library expects tools to wrap return values in a complex data type.
Pass this function a string or an array of strings, and it does this work for you.

* `getDeeplLanguages()`: both language-list tools call the same DeepL client method pattern.
This helper chooses the correct DeepL SDK method, calls it, and formats the results for MCP.

* `handleError()`: given an error from the DeepL SDK, it writes the error to the console, then sends the message back to the client in MCP format.

### Error checking
Each tool handles basic API access errors. To make this simpler, you could omit that logic in the functions that call the API. For example:

```js
async function getDeeplLanguages(sourceOrDestination) {
  const method = sourceOrDestination == 'source' ? 'getSourceLanguages' : 'getTargetLanguages';

  const languages = await deeplClient[method]();
  return mcpTextContentify(languages.map(JSON.stringify));
}
```

Of course, you might regret that when you're trying to debug.

### Input checking
Our tools don't do much manual input checking, because we've given clients two ways to understand what sort of input we'll accept:
* the `description` parameter
* real-time type checking using `zod`

Yes, Typescript lets you check your types while you're writing code and at build time,
but once your code is transpiled to JavaScript, Typescript's out of the picture.
Zod lets you check input at runtime - and AI clients can leverage this to find out
not just whether your tool expects, say, a string, but even whether you want one of a fixed set of values. This is why `server.tool()` wants you to pass it an input schema using the likes of `zod`.

## Development and testing
The MCP Inspector is indispensable for testing and debugging your server.
Assuming you've installed `npx`, you can run the MCP Inspector from your directory like this:

```bash
npx @modelcontextprotocol/inspector node deepl-simple.js
```

If you don't have `npx`, you should be able to install it like this:

```bash
npm install -g npx
```

## License
This project follows the same license as the parent repository.

Have fun!
