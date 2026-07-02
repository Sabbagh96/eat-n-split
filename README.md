# Eat-N-Split

A React app for splitting bills with friends.

The app allows users to add friends, select a friend, enter a bill value, choose who paid, and automatically update the balance between the user and the selected friend.

## Features

- Display a list of friends
- Show each friend's current balance
- Add a new friend with a name and avatar image
- Select or close a friend
- Split a bill with the selected friend
- Choose who paid the bill
- Automatically calculate each person's share
- Update the balance after splitting the bill

## Tech Stack

- React
- JavaScript
- CSS
- Create React App

## What I Practiced

This project focuses on React state management and component communication.

I practiced:

- Managing state with `useState`
- Passing data with props
- Passing callback functions to child components
- Controlled form inputs
- Conditional rendering
- Derived state
- Updating arrays immutably
- Lifting state up
- Handling form submission

## How The App Works

The app starts with an initial list of friends.

Each friend has:

- `id`
- `name`
- `image`
- `balance`

The `balance` value controls the message shown in the UI.

```txt
balance > 0  => the friend owes you money
balance < 0  => you owe the friend money
balance === 0 => both are even
```

## Main Components

### App

`App` is the main parent component.

It stores the important state:

- `friends`
- `showAddFriend`
- `selectedFriend`

It also contains the main functions that update the app.

### Button

`Button` is a reusable component.

It receives:

- `children`
- `onClick`

This keeps the button style consistent across the app.

### FriendsList

`FriendsList` receives the friends array and renders one `Friend` component for each friend.

### Friend

`Friend` displays one friend.

It shows:

- image
- name
- balance message
- select / close button

### FormAddFriend

`FormAddFriend` is used to add a new friend.

It uses controlled inputs for:

- friend name
- image URL

When the form is submitted, it creates a new friend object and sends it to `App`.

### FormSplitBill

`FormSplitBill` is used to split a bill with the selected friend.

It manages:

- bill value
- user's paid amount
- who paid the bill

The friend's expense is calculated from the bill value and the user's expense.

## Important Logic

### Adding a Friend

A new friend is added by creating a new object and updating the friends array immutably.

```js
setFriends((friends) => [...friends, friend]);
```

This creates a new array instead of changing the old one directly.

### Selecting a Friend

When a friend is selected, the split bill form appears.

If the same friend is clicked again, the selected friend is cleared.

This allows the user to open and close the split form.

### Splitting a Bill

When the user submits the split bill form, the app calculates how the balance should change.

If the user paid the bill, the friend owes the user their share.

If the friend paid the bill, the user owes the friend their share.

```txt
If you paid:
friend balance increases by the friend's expense

If the friend paid:
friend balance decreases by your expense
```

Example:

```txt
Bill value: 50
Your expense: 40
Friend's expense: 10
Who paid: You

The friend owes you 10.
```

## Project Status

Completed as part of my React learning path.

The project focuses on state management, forms, props, and updating data in React.
