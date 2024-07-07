
I’m really happy to share that I have been selected into Rocket.Chat for GSoC’24. The project I have been selected for revolves around creating an in-channel GIF generator, which allows users to generate GIF’s directly from RocketChat.

For those, who are not familiar with RocketChat it is an open-source alternative to Slack, it allows organization to deploy their own messaging instance. Similar to Slack, RC also allows users to install apps/plugins and my task was to create an RC App that would allow users to generate GIF in RC.

### Little about RC Apps

RocketChat Apps are built and powered by the Apps.Engine Framework and are written in strongly typed TypeScript. The main component of any RC App is the slash command, which allows user to interact with the app. This is similar to the /slashcommand found in Notion or Slack.

Some other facts about RC Apps are:

* RC has it’s own UI library called [Fuselage](https://github.com/RocketChat/fuselage). Thus if you want any UI component in your RC App, you will be utilizing Fuselage.

* RC App, also allows web hooks which can be used to ping your RC App with external API’s.

* Each RC App has a set of preferences, which can be either available to all users or just the admin. Think of preferences of being similar to environment variables here.

* Lastly, RC Apps also have persistence enabling you to save data based on associations which can be a random string, a user, a room, a channel and a mix of any of these.

### About the issue I encountered

So, I wanted that the user should enter a query and I should generate a set of 4–5 prompts using a LLM. Those 4–5 prompts would be shown to the user in a preview block the RC Apps Framework provides us.

![](https://cdn-images-1.medium.com/max/2038/0*2TOdjd7Vy6Wp82zJ)
> *Above you can see the preview block, displaying a set of prompts based on the query provided.*

The issue I was facing was quite popular with text fields, i.e receiving continuous text updates and in turn making multiple API requests. This is a typical problem in web development and my mentor suggested me to resolve it using debouncing and throttling. In case you don’t know about debouncing/throttling [here](https://medium.com/nerd-for-tech/debouncing-throttling-in-javascript-d36ace200cea) is a resource to get a basic understanding.
> *The basic idea is to await for some time, and if no request is received in that time simply send the API request. If any request is received in that time, cancel the old request and start the timer again. In this way only one request is executed.*

While the debounce() function solves the issue most of the times, in my case the plain implementation didn't help. Below I have displayed the typical flow of the debouncing process:

![](https://cdn-images-1.medium.com/max/2046/0*G_x0GG95Vqswy0eY)
> *You can see in the above image, the flow is unidirectional and the onChange() function doesn't really care about the return value of  the debouncedFn().*

This was not enough for me as I was implementing it under the RC Apps Framework I had a few constraints.

* Firstly, I required the debounce() function to return some value. However, de-bouncing doesn't care about the cases of the cancelled requests. In our case we require some value to be returned even if the request is to be cancelled.

* Secondly, I needed that the debounce() should return the value after performing the API request, thus I would require to await the de-bounce function. This means I would have to await the de-bounced function which is not usually how de-bouncing is implemented.

## The Solution

To solve this issue, I decided to modify the normal de-bounce function to incorporate my specific needs. The basic de-bounce function looks like this:

```ts
    function debounce(cb, delay = 1000) {
      let timeout;
      return (...args) => {
        clearTimeout(timeout)
        timeout = setTimeout(() => {
          cb(...args)
        }, delay)
      }
    }
```

This is enough for a simple text field making text updates however this is not sufficient in my case. Thus I modified it to incorporate Promises, which would help me in awaiting the de-bounced function and returning the value it returns.

* By design, I went ahead with resolving as undefined for each cancelled request.

* For each successful request, I resolve with whatever the function has to return.

## My Implementation

```ts
    // generic function to debounce multiple requests to the same function
    // ensures that only the last request is executed
        function debounce<T>(
            func: (...args: any[]) => Promise<T>,
            delay: number
        ): () => Promise<T> {
            let debounceTimer: NodeJS.Timeout | null = null;
            // store to resolve the old/ongoing promise as undefined,
            // if a new request is received
            let resolveCurrent: ((value?: any) => void) | null = null;
            return function (...args: any[]) {
                if (debounceTimer) {
                    clearTimeout(debounceTimer);
                    if (resolveCurrent) {
                        // received a new request, resolve the old/ongoing promise as undefined
                        resolveCurrent(undefined);
                    }
                }
                return new Promise<T>((resolve, reject) => {
                    resolveCurrent = resolve;
                    debounceTimer = setTimeout(async () => {
                        try {
                            const result = await func(...args);
                            resolve(result);
                        } catch (error) {
                            reject(error);
                        } finally {
                            debounceTimer = null;
                            resolveCurrent = null;
                        }
                    }, delay);
                });
            };
        }
```

In the above implementation we store the resolveCurrent, to ensure we return undefined for the cases where we cancel the request. For normal cases we await the execution of the function passed and then return whatever it returns.

Now the implementation of this de-bounced function can be easily awaited and if we get undefined it means a newer request is being processed and if it returns a truthy value it means the newest request was successfully executed.

Using this function I was able to implement the preview capability while ensuring good performance and user experience within the Apps Engine Framework.

