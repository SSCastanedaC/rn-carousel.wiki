Let's create an easy customizable carousel with indicator from scratch in React Native for Android and iOS.

Demo: https://snack.expo.io/Sk8qkFw6N

First, create two variables. The variable **slides** will storage a list of dictionaries containing images and texts for our carousel, and the variable **itemActive** will storage the item which is active.

Now, in the render return method, create a **ScrollView** with the following properties:
* horizontal -> Indicates the scroll is horizontal
* pagingEnabled -> Paginates the components
* showsHorizontalScrollIndicator={false} -> Hides the default scroll indicator
* onScroll={(event: Object) => this.setState({activeItem: Math.round((event.nativeEvent.contentOffset.x)/width)}) -> Update our **itemActive** variable depending the horizontal position

Within the **ScrollView**, map the slides variable and create a **View** component. And within that **View**, create your **Image** and **Text** component to render the information stored in your **slides** variable.

Now, create a **View** component. Add flexDirection:'row' to styles for this component, this will indicate that components inside will align horizontally. Within the View, map around the **slides** variable and create an **Image** component and add the following property:

source={this.state.activeItem == key ? require('./assets/circle-salmon.png') : require('./assets/circle-white.png')}

This will render a salmon circle if item is active, and a white circle if not. Also, you can use Icons and change the styles depending the value of this.state.activeItem.

Now, add styles for containers, images and text to customize your carousel.

