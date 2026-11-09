# Pizza Planet Express — Usage

**Page 3 of 4 · Customer guide**

[1. Home](https://github.com/fausto-gonzalez/VCC_3/wiki/Home) | [2. Installation](https://github.com/fausto-gonzalez/VCC_3/wiki/02-Installation) | [3. Usage](https://github.com/fausto-gonzalez/VCC_3/wiki/03-Usage) | [4. Contributing & Credits](https://github.com/fausto-gonzalez/VCC_3/wiki/04-Contributing-and-Credits)

## On this page

- [Pizza Planet Express — Usage](#pizza-planet-express--usage)
  - [On this page](#on-this-page)
  - [Before you begin](#before-you-begin)
  - [Browse the menu](#browse-the-menu)
  - [Build your own pizza](#build-your-own-pizza)
  - [Review the cart and offers](#review-the-cart-and-offers)
  - [Complete a demonstration order](#complete-a-demonstration-order)
  - [Track an order](#track-an-order)
  - [Use loyalty rewards](#use-loyalty-rewards)
  - [Read and submit reviews](#read-and-submit-reviews)
  - [Example walkthrough](#example-walkthrough)

## Before you begin

Start the application using the [installation guide](https://github.com/fausto-gonzalez/VCC_3/wiki/02-Installation).

This page describes the intended customer experience from the client brief. Screen labels are proposed labels and may change during development. Features should be tested only when implemented. Use fictitious details for demonstration orders.

## Browse the menu

1. Open **Menu** from the main navigation.
2. Explore specialty pizzas and any available sides or drinks.
3. Select an item to view its description, ingredients, available sizes, and price.
4. Choose the available options and quantity.
5. Select **Add to Cart**.

Product details should make ingredient choices clear before an item is added. Menu filters, if implemented, should help customers narrow their choices without hiding essential product information.

## Build your own pizza

1. Open **Build Your Pizza**.
2. Choose a pizza size.
3. Select a crust and sauce.
4. Choose cheese and available toppings.
5. Review the visual preview and updated price.
6. Confirm the selected ingredients and quantity.
7. Select **Add to Cart**.

The pizza preview should update as toppings are selected or removed. The written ingredient list remains the authoritative summary of the customer's choices.

If a required selection is missing, the builder should display a clear message and preserve the choices already made.

## Review the cart and offers

Open **Cart** to review each pizza's size, ingredients, quantity, and price.

- Edit a pizza to change its options.
- Change quantities or remove unwanted items.
- Enter an eligible promotional code if that feature is available.
- Check the subtotal, discount, applicable taxes, delivery fee, and final total.

Discount conditions should be visible before checkout. Invalid or expired codes should produce a helpful message without clearing the cart. Prices and reward rules are not defined in this brief; the implementation must supply them.

## Complete a demonstration order

1. Select **Checkout**.
2. Enter the required sample contact and delivery details.
3. Review any delivery instructions and the complete order summary.
4. Correct highlighted errors, such as an empty required field.
5. Select **Place Order**.
6. Review the confirmation and order reference.

For the classroom prototype, order submission should be simulated and clearly identified as a demonstration. Do not enter real payment information. A successful demo confirmation does not place an order with a restaurant.

## Track an order

Open **Track Order** using the order reference or confirmation page, depending on the implementation.

| Stage | Meaning |
| --- | --- |
| Confirmed | The order has been accepted |
| Preparing | Ingredients are being assembled |
| Baking | The pizza is in the oven |
| Out for delivery | The order is on its way |
| Delivered | The delivery is complete |

The intended production experience includes real-time updates. A prototype may demonstrate these stages with simulated data and should label them accordingly. Any estimated arrival time should be identified as an estimate.

## Use loyalty rewards

If accounts and rewards are implemented:

1. Sign in to a demonstration account.
2. Open **Rewards** to view its sample balance.
3. Read the earning and redemption rules.
4. Select an eligible reward during checkout.
5. Confirm that the order summary reflects the reward.

Points should be awarded according to the published rules, such as after a completed order. The brief does not specify a points rate or redemption threshold.

## Read and submit reviews

Visit the **Reviews** area to read customer feedback. If review submission is available, select a rating and write a short, relevant comment about the order experience.

Submitted reviews should show whether they were saved or are awaiting moderation. Sample reviews must be labeled as demonstration content.

## Example walkthrough

Use this scenario when reviewing the prototype:

1. Build a medium pizza with tomato sauce, cheese, mushrooms, and peppers, where these options are available.
2. Verify that the preview and ingredient summary match.
3. Add the pizza to the cart and change its quantity to two.
4. Confirm that the total updates correctly.
5. Complete a simulated checkout using sample details.
6. Open the resulting order and inspect its demonstration tracking status.

If something fails, follow the [bug reporting instructions](https://github.com/fausto-gonzalez/VCC_3/wiki/04-Contributing-and-Credits#reporting-bugs).

---

**Previous:** [← 2. Installation](https://github.com/fausto-gonzalez/VCC_3/wiki/02-Installation)  
**Next:** [4. Contributing & Credits →](https://github.com/fausto-gonzalez/VCC_3/wiki/04-Contributing-and-Credits)
