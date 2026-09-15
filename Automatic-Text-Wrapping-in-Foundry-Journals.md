# Automatic Text Wrapping
I finally cracked the code on text wrapping via CSS. If you read an official adventure in book or .pdf form you can see that Paizo lays out their content in two columns, complete with read aloud sections, side-bars, and inserted images. I discovered that Demiplane uses the `shape-outside` property to wrap the text very closely around the edges of the images for a few of their adventures [like A Few Flowers More](https://app.demiplane.com/nexus/pathfinder2e/sources/a-few-flowers-more/adventure#TheBreachModerate4), and this inspired me to attempt the same thing in Foundry. I was able to “figure” out a technique that works for me, which I will now share.

Here’s my quick assumptions. I’m assuming that you’ve already followed one of my guides and have an adventure page, and have injected your CSS file into Foundry using my module or by creating your own. I’m assuming that you have an image with built in transparency, like a .png or .webp, if you have a .jpeg the image may not have transparency so it will take more work. We need to make a few tweaks to the existing style rules for `<figure>` HTML elements. As a reminder, here’s the style rules from my [guide](https://github.com/MustardMan42/Masterful-CSS-Module#step-3-embedding-an-image) for `<figure>` elements:

```css
figure.insert {
   float: right;
   max-width: 33%;
   margin: 0;
}
figure.insert figcaption {
   font-family: 'Gelasio';
   text-transform: uppercase;
   font-style: unset;
}
figure.insert img {
   border: none;
   box-shadow: none;
}
```

To facilitate this feature we need to remove the `float` and `width` rules from the figure itself and instead have them apply only to the `figure.insert figcaption` and the `figure.insert img`. The only rule remaining under the `figure.insert` is the margin.

Under the `figure.insert figcaption` we need to add a `float: right`, a `clear: right`, a `width: 33%`, and a `padding-top: 0.25em` I also add a `margin: 0` for the caption, personally.

Under `figure.insert img` we need some of the same rules, a `float: right`, a `width: 33%`, and a few others. You may already have a `box-shadow: none` rule but if you don’t consider adding one. Most importantly you need a new rule with `shape-image-threshold`, and set that to `0.1`. Optionally, you can set a `margin-bottom` of about `-1em`, but your mileage will vary on that front, it will depend on the size of your caption and the bounding box of each image. Your finished style rules should look something like this:

```css
figure.insert {
  margin: 0;
}
figure.insert figcaption {
  float: right;
  clear: right;

  width: 33%;
  margin: 0;
  padding-top: 0.25em;

  font-family: 'Gelasio';
  text-transform: uppercase;
  font-style: normal;
}
figure.insert img {
  float: right;
  width: 33%;
  border: none;
  margin-bottom: -1em;
  box-shadow: none;
  shape-image-threshold: 0.1;
}
```

Save your CSS file and load or reload Foundry

Here’s a page in Foundry with text and an image from a Pathfinder Adventure. This technique is system neutral but I love Pathfinder so I typically am adapting adventures from that system.

Open the HTML view of the Journal and scroll to the image. You should see some HTML code that looks something like the following:

```html
<figure class="insert">
    <img src="modules/your-awesome-module-name/assets/a-cool-picture.webp">
    <figcaption>A Cool Caption</figcaption>
</figure>
```

This `<figure>` already has a class of insert, but we need to add a style rule in HTML to this image. Inside the carat, but not inside the quote with the file path, we want to type or copy/paste:
```html
style="shape-outside: url()"
```
You can write that down and then I would keep it in a notepad or in a journal in Foundry so you can copy and paste it easily. You can also press the Windows Key + V to see your copy history and select it from there.

Inside the parentheses for the `url()`, we need to add the file path. Simply select the whole file path from `src="modules/your-awesome-module-name/assets/a-cool-picture.webp"` and paste that into the parentheses.

Your final code will look something like this:

```html
<figure class="insert">
    <img src="modules/your-awesome-module-name/assets/a-cool-picture.webp" style="shape-outside: url(modules/your-awesome-module-name/assets/a-cool-picture.webp)">
    <figcaption>A Cool Caption</figcaption>
</figure>
```

Once you save the journal the shape of the image will automatically be used to wrap the text closely around it.

You will need to navigate around your journal and insert that style rule via HTML to each image that you want to have the text wrap like this. Every time that you do this you will need to copy and paste the file path that matches the image into the `url()`.

To tweak this behavior you can open the inspector using F12 and click on this little arrow on the top left part of the panel. If you hover over the image you should see a purple shape covering the image, that is the shape that is used to wrap the text. Click on the image and the element will pull up in this giant dropdown menu, you can hover over the element in the panel to see the purple shape as well. If the shape looks wrong or the spacing isn’t the way you want, this panel is where you can start messing with the margins of the different elements. There’s a visual editor over here which shows the value for the margin, border, and padding in each direction, you can edit it here but it can be a little more finicky.

Since we’re talking about inserted images with captions, I want to quickly point out a tweak you can make to your `<figcaption>` element. If you have a long caption it may spill over longer than one line, but you might find it annoying to have it change between one line and two as you re-size the page. If you open the HTML view you can force the caption to split using the `<br>` element, this is basically a linebreak you can place inside an HTML element. That would like something like this:

```html
<figure class="insert">
    <img src="modules/your-awesome-module-name/assets/a-cool-picture.webp" style="shape-outside: url(modules/your-awesome-module-name/assets/a-cool-picture.webp)">
    <figcaption>A Caption That Is<br>Actually Really Long</figcaption>
</figure>
```

# Manual Text Wrapping
Before closing I will impart an ancient wisdom to you regarding manually creating the "shape" of a `shape-outside` rule. It is possible to set `shape-outside` to a standard shape like a square or a circle, or even a complex shape you can draw. The issue is it's hard to do that in Foundry. If you host Foundry remotely, and access your hosted server via FireFox, there is a way to edit the shapes however.

Open the HTML view of your journal and navigate to an inserted image. Add the following into the `<img>`
```html
style="shape-outside: polygon(0% 0%, 0% 100%, 100% 100%, 100% 0%)"
```
Now press F12 to open the inspector and use the Element Picker arrow to click on the image. If you look in the style rules panel you'll see that rule under "This Element", but you can click on the polygon symbol. This will cause a rectangle to appear around your image in the journal, and you can move the round handles around to adjust the shape. If you double-click on a line between the handles it will create a new handle, double-click on an existing handle to delete it. You will need to copy the adjusted `polygon(x% y%, x% y%, x% y%, x% y%,)` from the style window and paste that into the HTML of your journal to save that adjusted shape.

You will still need to adjust your CSS rules as specified above.

There's not a strong advantage to this method over the automatic one, but it could be useful if the transparency of your image is not consistent. You could also use this if the automatic shape is too small or too big. Even in that case it would probably be easier to add another style rule to the image in the form of `shape-margin` and set it to a small positive or negative value like `0.1em` or `-0.1em`.

If you do choose to do this method, make sure the x and y values of `polygon()` stay as percentages, if you put in numbers without a percentage symbol the browser will probably treat them as pixel coordinates which will not scale properly then the journal is resized for different monitors. For more information about the `shape-outside` rule I recommend looking at the [Mozilla Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/shape-outside)