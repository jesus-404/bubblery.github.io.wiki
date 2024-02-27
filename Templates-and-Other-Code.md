# Description
In the development of the website, Bootstrap was used to import pre-built components. Meanwhile, React.Js and SASS were used to create custom reusable components with differences being props cointaining varying data across all components.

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
Given the code snippet above, we first import the object "GiftCardItems" containing data of each Gift Card. By iterating over it using map(), we can destructure the data into its elements of "img", "title", and "key" to be used by the pre-built card from bootstrap. Each iteration of the object will be then stored in the variable GiftCards making it a dynamic template with only its image, title, and description fields changed meanwhile keeping the same style and layout. This type of dynamic template is used throught the website as many components use the same template style and layout.
# Links 
# Links