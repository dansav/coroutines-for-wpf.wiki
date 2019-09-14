Welcome to the coroutines-for-wpf wiki!

Example code:
```C#

private void OnClick()
{
    Executor.StartCoroutine(GreetTheWorld());
}

private IEnumerator GreetTheWorld()
{
    TextBlock1.Text = "Hello ...";

    yield return new WaitForSeconds(2.0);

    TextBlock1.Text = "Hello World!";
}

```
