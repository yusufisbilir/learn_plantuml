# E-Commerce System Class Diagram

A comprehensive PlantUML class diagram modeling an e-commerce system with customers, products, orders, and payment processing.

## Overview

This project contains a detailed UML class diagram that represents the core components of an e-commerce platform, including:

- **Customer Management**: User accounts and profiles
- **Product Catalog**: Product information and inventory
- **Shopping Cart**: Cart management and item handling
- **Order Processing**: Order lifecycle and management
- **Payment System**: Payment processing and methods

## Class Diagram

![E-Commerce System Class Diagram](diagram.png)

## Diagram Structure

### Core Classes

- **Person** (Abstract): Base class for all user types
- **Customer**: Extends Person, represents customers with shopping capabilities
- **Product**: Represents items available for purchase
- **Cart/CartItem**: Shopping cart functionality
- **Order/OrderItem**: Order management and processing
- **Payment**: Payment processing with multiple methods

### Key Features

- ✅ **Object-Oriented Design**: Proper inheritance, encapsulation, and polymorphism
- ✅ **Comprehensive Relationships**: Composition, aggregation, and association relationships
- ✅ **Status Management**: Enums for order and payment status tracking
- ✅ **Interface Implementation**: IPayment interface for payment abstraction
- ✅ **Data Integrity**: Proper access modifiers and validation methods

## File Structure

```
learn_plantuml/
├── diagram.puml          # Main UML class diagram
├── diagram.png           # Generated diagram image
└── README.md            # This documentation
```

## How to Use

### Prerequisites

- [PlantUML](http://plantuml.com/) installed
- Java Runtime Environment (required for PlantUML)
- Optional: VS Code with PlantUML extension for live preview

### Viewing the Diagram

1. **Online Viewer**:

   - Copy the content of `diagram.puml`
   - Paste it into [PlantUML Online Server](http://www.plantuml.com/plantuml/uml/)

2. **Local Generation**:

   ```bash
   # Generate PNG image
   java -jar plantuml.jar diagram.puml

   # Generate SVG
   java -jar plantuml.jar -tsvg diagram.puml
   ```

3. **VS Code Extension**:
   - Install "PlantUML" extension
   - Open `diagram.puml`
   - Press `Alt+D` to preview

## Class Relationships

### Inheritance

- `Customer` extends `Person`

### Composition (Strong Ownership)

- `Customer` owns `Cart`
- `Cart` contains `CartItem`
- `Order` contains `OrderItem`
- `Order` has `Payment`

### Association

- `CartItem` references `Product`
- `OrderItem` references `Product`
- `Customer` places `Order`

### Interface Implementation

- `Payment` implements `IPayment`

## Business Logic Flow

1. **Customer Registration**: Customer extends Person with additional e-commerce features
2. **Product Browsing**: Products with stock management and availability checking
3. **Cart Management**: Add/remove items, calculate totals
4. **Order Placement**: Convert cart to order with payment processing
5. **Payment Processing**: Multiple payment methods with status tracking
6. **Order Fulfillment**: Status updates from pending to delivered

## Design Patterns Used

- **Abstract Factory**: Person as abstract base class
- **Strategy Pattern**: Multiple payment methods via IPayment interface
- **State Pattern**: Order and Payment status enums
- **Composite Pattern**: Cart containing multiple CartItems

## Key Enums

### OrderStatus

- `PENDING`: Order placed but not processed
- `PROCESSING`: Order being prepared
- `SHIPPED`: Order dispatched
- `DELIVERED`: Order completed
- `CANCELLED`: Order cancelled

### PaymentStatus

- `PENDING`: Payment initiated
- `COMPLETED`: Payment successful
- `FAILED`: Payment failed
- `REFUNDED`: Payment refunded

### PaymentMethod

- `CREDIT_CARD`: Credit card payment
- `DEBIT_CARD`: Debit card payment
- `PAYPAL`: PayPal payment
- `CRYPTO`: Cryptocurrency payment

## Extensibility

The diagram is designed for easy extension:

- **New User Types**: Extend Person class (e.g., Admin, Vendor)
- **Additional Payment Methods**: Add to PaymentMethod enum
- **Order Types**: Extend Order class for different order types
- **Product Categories**: Add category management to Product

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes to the PlantUML diagram
4. Update this README if necessary
5. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Created as a learning project for PlantUML and UML class diagram design.

## Related Resources

- [PlantUML Documentation](http://plantuml.com/)
- [UML Class Diagram Guide](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-class-diagram-tutorial/)
- [Object-Oriented Design Principles](https://en.wikipedia.org/wiki/SOLID)

---
