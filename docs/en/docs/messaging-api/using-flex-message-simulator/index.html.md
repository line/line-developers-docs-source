# Tutorial - Create a digital business card with Flex Message Simulator

Flex Messages are messages that can be freely customized based on [CSS Flexible Box (CSS Flexbox)](https://www.w3.org/TR/css-flexbox-1/). Depending on your needs, you can adjust the size of the message, allocate text, images, and icons in specific locations, and add interactive buttons.

In this tutorial, you'll learn how to use [Flex Message Simulator](https://developers.line.biz/flex-simulator/) to create a digital business card. Flex Message Simulator is a tool to help you brainstorm, design, and prototype Flex Messages **without writing code**. If you are new to Flex Messages, see [Sending Flex Messages](https://developers.line.biz/en/docs/messaging-api/using-flex-messages/) first.

## Goal 

The outcome of this tutorial is a digital business card as shown below. You can get the outcome defined in JSON from this [download link](https://developers.line.biz/media/code-samples/flex-message-simulator-example.json). However, we recommend that you go through this tutorial to become familiar with Flex Message Simulator. We guarantee, this tool will become very handy for dealing with various use cases for Flex Messages.

![Finished digital business card](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/final-output-en.webp)

## Before you start 

To follow this tutorial, we recommend that you read [Messaging API overview](https://developers.line.biz/en/docs/messaging-api/overview/) and [Send Flex Messages](https://developers.line.biz/en/docs/messaging-api/using-flex-messages/), before you get started. Also, read on this section to learn about Flex Message Simulator if you are new to the simulator. If you're familiar with the simulator, [start with the tutorial](https://developers.line.biz/en/docs/messaging-api/using-flex-message-simulator/#select-flex-message) right now.

### Learn about Flex Message Simulator 

Flex Message Simulator is a tool with which you can compose and preview a Flex Message. You don't have to set up a development environment or write code to compose Flex Messages and send Flex Messages to preview.

First, open [Flex Message Simulator](https://developers.line.biz/flex-simulator/). If you aren't logged in to the [LINE Developers Console](https://developers.line.biz/console/), you're prompted to log in. If you have a LINE Developers account, log in with your account. If not, click **Create an account** and create one.

The UI of Flex Message Simulator has three areas:

- **Tree view area (left)**: Displays and lets you edit the data structure of the Flex Message.
- **Preview area (center)**: Displays the Flex Message generated with the data specified in the tree view area and property area.
- **Property area (right)**: Lets you set the properties of the item selected in the tree view area. The simulator uses the data entered here to generate a Flex Message.

![Flex Message Simulator layout](https://developers.line.biz/media/messaging-api/using-flex-messages/flex-message-simulator-en.webp)

If you hover over an item in the tree view area, the corresponding area is highlighted in the preview area.

![Highlighted preview of an item in the tree view](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/highlight-preview.webp)

#### You can use Flex Message layout presets 

Flex Message Simulator offers predefined Flex Message layouts.

To use a predefined layout, click **Showcase** at the top right of the simulator. Choose a layout and click **Select**.

![Flex Message Simulator Showcase](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/showcase.webp)

<!-- note start -->

**About layout**

In this tutorial, we don't use a predefined layout. We'll create a Flex Message from scratch.

<!-- note end -->

#### You can copy the Flex Message in JSON 

To copy a Flex Message as JSON, click **View as JSON** at the top right of the simulator. Select all the JSON displayed in the dialog and copy it.

![View as JSON button in the menu bar](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/view-as-json.webp)

### Skip the tutorial and go straight to the outcome 

To skip reading through the instructions and jump right to preview the outcome, [download](https://developers.line.biz/media/code-samples/flex-message-simulator-example.json) the Flex Message object in JSON. To preview the outcome in Flex Message Simulator:

1. Click **View as JSON**. A dialog with JSON data is displayed.
1. Delete the content in the dialog.
1. Copy and paste the content of the downloaded JSON file into the dialog.
1. Click **Apply**. The Flex Message you pasted appears in the preview area.

![Sample JSON pasted into the dialog](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/confirm-example-code-output-en.webp)

## 1. Select container type 

Now that we learnt about Flex Message Simulator, let's get started to create a digital business card. We only need one bubble to create a business card, so we'll set our Flex Message container to the [bubble type](https://developers.line.biz/en/docs/messaging-api/flex-message-elements/#bubble).

To create a bubble container, click **New** and select **bubble** from the drop-down menu.

![Select Bubble Type Container](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/select-bubble-type.webp)

For more information about the types of containers, see [container](https://developers.line.biz/en/docs/messaging-api/flex-message-elements/#container).

## 2. Add a header 

In the container we created, let's add a header to show the company name. A header is a type of a [block](https://developers.line.biz/en/docs/messaging-api/flex-message-elements/#block) and so are hero, body, and footer. Header is mainly used to display the message subject or content heading.

![The header, hero, body, and footer nodes and their corresponding blocks in the preview](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/elements.webp)

1. To add a header, select **bubble** in the tree view area. Click **+** at the top left and select **Header**.

   ![Menu for adding a header](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-header.webp)

1. In the tree view area, select the **header** node you added. In the property area, enter `#00B900` in the **backgroundColor** field, then click outside the field.

   <!-- tip start -->

   **Move focus away from the field to apply changes**

   Changes appear in the preview area when the field loses focus, such as when you click outside it. The following steps assume you move focus away after editing a field.

   <!-- tip end -->

   ![Set the header background color](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/set-header-color.webp)

1. Add a text in the header:
   1. From the tree view, click the **box [vertical]** node under **header**.

      <!-- tip}

      Vertical box is one of the box types for Flex Messages, that determines how the box's child components are placed within the box. For more information, see [Box component orientation](https://developers.line.biz/en/docs/messaging-api/flex-message-layout/#box-component-orientation).

      ::

   1. Click **+** in the tree view and then **Text** from the drop-down menu. A **text** node is created under the **box [vertical]** node.
   1. In the tree view, click the **text** node you added.
   1. In the property area, replace "hello, world" in the **text** field with "Flex Message Corp".

We made the header distinguishable with the new background color, but the header text is a bit difficult to read. Let's make the text stand out with a new color and style. In the tree view, click the text node and set the **color** property to `#FFFFFF` and **weight** to `bold`.

Now you should see something like this. We have a distinguishable header with the text clearly visible.

![Business card with a header](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-header-final.webp)

## 3. Add an image 

One way to supplement a digital business card visually is to add an image. With Flex Message Simulator, adding or styling an image couldn't be easier. To add an image, we'll use the [hero block](https://developers.line.biz/en/docs/messaging-api/flex-message-elements/#block) which is mainly used to display image type content.

1. In the tree view area, select **bubble**. Click **+** at the top left and select **Hero: image**. The default image appears in the preview area.

1. To change the image, click the **image** node in the tree view area. In the property area, enter the image URL in the **url** field. For the tutorial, use the URL of <FileLink file="/media/messaging-api/using-flex-message-simulator/mary.png">this start -->

      **Image requirements**

   You can't upload image files to Flex Message Simulator. Specify a URL to an image that is uploaded on the web. The image and the image URL must satisfy these conditions:
   - Protocol: HTTPS (TLS 1.2 or later)
   - Image format: JPEG or PNG
   - Max image size: 1024 x 1024 px
   - Max file size: 10 MB

   <!-- tip}

      Vertical box is one of the box types for Flex Messages, that determines how the box's child components are placed within the box. For more information, see [Box component orientation](https://developers.line.biz/en/docs/messaging-api/flex-message-layout/#box-component-orientation).

      ::

   1. Click **+** in the tree view and then **Text** from the drop-down menu. A **text** node is created under the **box [vertical]** node.
   1. In the tree view, click the **text** node you added.
   1. In the property area, replace "hello, world" in the **text** field with "Flex Message Corp".

We made the header distinguishable with the new background color, but the header text is a bit difficult to read. Let's make the text stand out with a new color and style. In the tree view, click the text node and set the **color** property to `#FFFFFF` and **weight** to `bold`.

Now you should see something like this. We have a distinguishable header with the text clearly visible.

![Business card with a header](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-header-final.webp)

## 3. Add an image 

One way to supplement a digital business card visually is to add an image. With Flex Message Simulator, adding or styling an image couldn't be easier. To add an image, we'll use the [hero block](https://developers.line.biz/en/docs/messaging-api/flex-message-elements/#block) which is mainly used to display image type content.

1. In the tree view area, select **bubble**. Click **+** at the top left and select **Hero: image**. The default image appears in the preview area.

1. To change the image, click the **image** node in the tree view area. In the property area, enter the image URL in the **url** field. For the tutorial, use the URL of <FileLink file="/media/messaging-api/using-flex-message-simulator/mary.png">this end -->

   <!-- tip start -->

   **File size recommendation**

   To display a message without delay, we recommend that you keep the size of each image file to 1 MB or less.

   <!-- tip end -->

The image appears in the preview, but it looks a little too large. Let's adjust its size.

![Add an image](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-image.webp)

To change the image size, click the **image** node from the tree view and set the maximum image width in the **size** property. For this tutorial, click the button next to the property's input field and the `xl` keyword from the drop-down list. You _can_ enter a value in pixels or %, instead. For more information, see the "size" property specification for [Image](https://developers.line.biz/en/reference/messaging-api/#f-image).

Next, clear the values of **aspectRatio** and **aspectMode** in the property area.

The image on the business card is now a little smaller.

![Business card with the image size set](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-image-final.webp)

## 4. Add a name 

A name in a business card is a must. Presenting key information such as a name in a noticeable style helps. To add a name under the image:

1. In the tree view, click the **box [vertical]** node under **body**.
1. Click **+** and then **Text** from the drop-down menu. A text node is created under the box node.
1. Click the **text** node from the tree view.
1. In the property area, enter a name in the **text** field. For this tutorial, enter "Mary Smith".

Like we did with the [header text](https://developers.line.biz/en/docs/messaging-api/using-flex-message-simulator/#add-header), let's style the name text. We want to increase the font size, make the font bold, and center align the text.

- **Size**: Set the **size** property to `xl`.
- **Bold**: Set the **weight** property to `bold`.
- **Center align**: Set the **align** property to `center`.

Now your business card has a name under the image:

![Business card with a name](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-name-final-en.webp)

## 5. Add a job title 

Another piece of information as important as a name in a business card is your job title. Let's add a job title under the name.

1. In the tree view, click the **box [vertical]** node under **body**.
1. Click **+** and then **Text** from the drop-down menu. A new text node is created.
1. Click the new **text** node from the tree view.
1. In the property area, enter a job title in the **text** field. For this tutorial, enter "Founder at Flex Message Corp".

Since we aligned the name to the center, we want to align the job title also to the center. While the text node is selected, set the **align** property to `center`.

Now your business card has a job title:

![Business card with a job title](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-job-title-final-en.webp)

## 6. Add a separator 

Later on, we'll add buttons to make the business card interactive. Before we do that, let's add a [separator](https://developers.line.biz/en/reference/messaging-api/#separator) to visually separate the information section and interactive section.

1. In the tree view, click the **box [vertical]** node under **body**.
1. Click **+** and then **Separator** from the drop-down menu. A separator is created right under the job title.

![Add a separator](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-separator-en.webp)

The gap between the separator and the job title is almost none. Let's give a room between the two by giving a [margin](https://developers.line.biz/en/reference/messaging-api/#separator) to the separator. For more information about margins, see [Separator](https://developers.line.biz/en/reference/messaging-api/#separator) in the Messaging API reference.

1. In the tree view, click the **separator** node.
1. In the property area, set the **margin** property to `md`.

Now you have a separator in your business card with some room:

![Business card with the separator margin set](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-separator-final-en.webp)

## 7. Add buttons 

As mentioned in step 6, we want to add buttons to make our business card interactive. We want to add two buttons under the separator. First, we want a component to group the buttons.

1. Click the **box [vertical]** under **body**.
1. Click **+** and then **Box** from the drop-down menu. A box node is created to add buttons to.

We want the buttons to execute an action when pressed. Available action types for buttons are [URI action](https://developers.line.biz/en/reference/messaging-api/#uri-action) and [postback action](https://developers.line.biz/en/reference/messaging-api/#postback-action). For this tutorial, we'll add buttons to:

1. [Jump to the company's website](https://developers.line.biz/en/docs/messaging-api/using-flex-message-simulator/#add-action-1)
1. [Open a registration form made with LIFF](https://developers.line.biz/en/docs/messaging-api/using-flex-message-simulator/#add-action-2)

### 7-1. Add a button to jump to the company's website 

To set a button to open the company's website:

1. In the tree view, click the **box [vertical]** created for the buttons.
1. Click **+** and then **Button** from the drop-down menu.
1. Click the **button [action]** node.
1. In the property area, scroll down to the **Action** section. By default, the **type** property is set to `uri`. Since we want to open a website URL, let's keep the value as is.
1. From the **Action** section, set the **label** property to "Visit our website". This becomes the button label.
1. To open a website, set the **uri** property to the URL of your choice.

<!-- note start -->

**Apply percent encoding to the URI**

[Percent-encode](https://en.wikipedia.org/wiki/Percent-encoding) the domain name, path, query parameters, and fragments in the `uri` property, with the UTF-8 encoding. For example, the final URL becomes `https://example.com/path?q=Good%20morning#Good%20afternoon` with these settings:

| Scheme | Domain name | Path  | Query parameter | Fragment       |
| ------ | ----------- | ----- | --------------- | -------------- |
| https  | example.com | /path | q=Good morning  | Good afternoon |

<!-- note end -->

Now we have a button in the business card to open the company website.

![Add a URI action button](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-uri-button-en.webp)

Like we did in the header text, name, and job title, we want to style the button. To make the tappable area more visible, we can add a color to the button. You can choose from three preset button styles to add the color with:

- **Primary**: Style for dark colored buttons
- **Secondary**: Style for light colored buttons
- **Link**: Renders the button like an HTML text link

We recommend that you use the link style if you have multiple buttons stacked vertically, as in our tutorial. Instead of coloring the background, let's apply the link style to our button:

1. In the tree view, click the **button** node.
1. In the property area, set the **style** property to `link`.

Your button should look something like this:

![Set the button style to link](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/change-button-color-en.webp)

### 7-2. Add a button to open a registration form made with LIFF 

Let's continue to add the rest of the buttons. For the second button, we want to add a [LINE Front-end Framework (LIFF)](https://developers.line.biz/en/docs/liff/overview/) URL to the business' registration form. You can create registration forms with LIFF and later send a new message to the user with the information you retrieved from the form. For more information on LIFF, see [Developing a LIFF App](https://developers.line.biz/en/docs/liff/developing-liff-apps/) or [Trying the LIFF starter app](https://developers.line.biz/en/docs/liff/trying-liff-app/).

To create the second button:

1. In the tree view, click the **box [vertical]** node that you created for the first button.
1. Click **+** and then **Button** from the drop-down menu. A button node is created.
1. In the tree view, select the **button [action]** node you added, then set the following properties in the property area.
   - Set the **style** property to `link`.
   - Set the **label** property to "Register with us".
   - Keep the **type** property to `uri`.
   - Set the **uri** property to a LIFF app URL.

Now we have the second button set with a LIFF URL:

![Add a LIFF button](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/add-liff-button-en.webp)

### 7-3. Add space above the buttons 

We have added both buttons, but the separator is too close to the first button. To leave more space between them, you can set [margin](https://developers.line.biz/en/docs/messaging-api/flex-message-layout/#margin-property) or [padding](https://developers.line.biz/en/docs/messaging-api/flex-message-layout/#padding-property) on the box component that contains both buttons. For this tutorial, we'll add padding to the top of the box.

1. In the tree view, click the **box [vertical]** that contains the two buttons you created.
1. In the property area, under the **Padding** section, set the **paddingTop** property to `10px`.

A gap now appears between the separator and the first button.

![Set the top padding of the box containing the buttons](https://developers.line.biz/media/messaging-api/using-flex-message-simulator/style-buttons-en.webp)

This is it. You completed this tutorial to create a digital business card!

## Next steps 

When you compose a Flex Message, export the result in JSON as introduced at the [beginning of this tutorial](https://developers.line.biz/en/docs/messaging-api/using-flex-message-simulator/#copy-json). This is handy when you want to send a Flex Message with the Messaging API. For more information, see [Call the Messaging API to send the Flex Message](https://developers.line.biz/en/docs/messaging-api/using-flex-messages/#sending-messages-with-the-messaging-api).

## Conclusion 

Flex Message Simulator is a simple tool to help you brainstorm, design, and prototype a Flex Message without writing code. Like this tutorial, there are a limitless number of use cases you can use Flex Messages for. Use Flex Message Simulator to conceptualize ideas, test prototypes, and speed up the creation of Flex Messages, without technical barriers. Create unique Flex Messages with Flex Message Simulator!

## Related pages 

- [Send Flex Messages](https://developers.line.biz/en/docs/messaging-api/using-flex-messages/)
- [Flex Message elements](https://developers.line.biz/en/docs/messaging-api/flex-message-elements/)
- [Flex Message layouts](https://developers.line.biz/en/docs/messaging-api/flex-message-layout/)
- [Flex Message](https://developers.line.biz/en/reference/messaging-api/#flex-message) (Messaging API reference)
