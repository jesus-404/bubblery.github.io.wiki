# Description
In the development of the website, Bootstrap was used to import pre-built components. Meanwhile, React.Js and SASS were used to create custom reusable components with differences being props containing varying data across all components.
```
import GiftCardItems from './data/giftCardItems';

const GiftCards = GiftCardItems.map( ({img, title, key}) => {
  return (
    <Card style={{ width: '14rem' }} className='border-0 item'>
      <a href={`#/menu/product?&item=${key}&other=true`}>
        <Card.Img variant='top' src={img} />
        <Card.Body>
          <Card.Title>{title}</Card.Title>
        </Card.Body>
      </a>
    </Card>
  )
})
```
Given the code snippet above, we first import the object "GiftCardItems" containing data of each Gift Card. By iterating over it using map(), we can destructure[[1]](#Links) the data into its elements of "img", "title", and "key" to be used by the pre-built card[[2]](#Links) from Bootstrap. Each iteration of the object will be then stored in the variable GiftCards making it a dynamic template with only its image, title, and description fields changed meanwhile keeping the same style and layout. This type of dynamic template is used throughout the website as many components use the same template style and layout.

Note: No website design templates were used. Only inspirations from Starbucks, Jamba Juice, and Sharetea.

Further developing the website, I used three outside sources such as ColorSpace[[3]](#Links) to generate a color palette, Gradient Backgrounds[[4]](#Links) for stylistic gradients, and CSS Scan[[5]](#Links) for box shadows.
# Links 
[1] “Rendering Lists – React,” react.dev. https://react.dev/learn/rendering-lists (accessed Feb. 26, 2024).

[2] “Cards | React Bootstrap,” react-bootstrap.netlify.app. https://react-bootstrap.netlify.app/docs/components/cards (accessed Feb. 26, 2024).

[3]“ColorSpace - CSS Gradient Color Generator,” Mycolor.space, 2024. https://mycolor.space/gradient (accessed Feb. 27, 2024).

[4]“Gradient Backgrounds – 🌈 The Best Gradient Sites All in One Place,” CSS Gradient. https://cssgradient.io/gradient-backgrounds/

[5]“Beautiful CSS box-shadow examples - CSS Scan,” getcssscan.com. https://getcssscan.com/css-box-shadow-examples
‌
‌