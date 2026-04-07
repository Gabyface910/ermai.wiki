ErmAI offers a bunch of services! Our claim to fame is that we make LLMs accessible in **just 3 lines of code**!

## Downloading ErmAI
Downloading ErmAI is really simple! Run these commands in your terminal:
```
git clone https://github.com/Gabyface910/ErmAI
cd ErmAI
pip install . --ignore-installed --break-system-packages
```
Or run this:
```
pip install git+https://github.com/Gabyface910/ErmAI.git
```
You can skip these extra flags at the end, but if it gives an error message, run the last command again **WITH** the flags.

Once you have ErmAI set up, make sure to get a **FREE** API key from [console.groq.com](https://console.groq.com).

## For users who installed a while back
If you feel like your release might not be up to date, run `ermai.manual()`. Before using a feature, check if it's in the ErmAI manual. If it's not, find out how to [update ErmAI](https://github.com/Gabyface910/ErmAI/wiki/Updating-ErmAI).

***

## Using ChatGPSimon
ChatGPSimon, our personal favorite app, is preprogrammed with the flagship ChatGPSimon personality. Below is a python example.
Run this script:
```python3
import ermai
ai = ermai.ChatGPSimon(api_key="YOUR_KEY")
print(ai.prompt(input("Ask ChatGPSimon: ")))
```

***

## Using Lumina
Lumina is a more general-purpose AI. You can make a custom Lumina client by running this script:
```python3
import ermai
ai = ermai.Lumina(api_key="YOUR_KEY", instruction="You are a helpful AI assistant.")
print(ai.prompt(input("Ask AI: ")))
```
***

## Translating languages with ErmAI
You can translate text from language to language using ErmAI!

**Example**
```python3
import ermai
interpreter = ermai.Translate(api_key="YOUR_KEY")
interpreter.translate(source="English", target="Spanish", text="Hello, world!")
# NOTE: You can delete "source" to make AI detect what language it came from.