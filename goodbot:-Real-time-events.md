The bot relies on the [real-time events](https://zulipchat.com/api/real-time-events) endpoint of the [Zulip REST API](https://zulipchat.com/api/rest), the most important of which is the `call_on_each_message()` function.
This endpoint allows us to process each message in real-time the way we want to.

`goodbot.py` instantiates a Zulip `client` inside the `goodbot` object with:
```python
bot = goodbot(config_file="~/zuliprc")
```
We can then use the real-time events queue to process each message with our defined `bot.process()` function:
```python
bot.client.call_on_each_message(bot.process)
```
