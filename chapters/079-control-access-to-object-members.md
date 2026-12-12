# 079 - Control Access to Object Members

**Course section:** Object-oriented PHP

**Prerequisites:** Chapter 077 - Initialize Objects with Constructors

**Core idea:** Visibility controls which code can read or call a property or method, helping a class protect its internal state.

| [Previous: Control Object Cleanup with Destructors](078-control-object-cleanup-with-destructors.md) | [All chapters](../README.md) | [Next: Extend Classes with Inheritance](080-extend-classes-with-inheritance.md) |
| --- | :---: | ---: |

## Compare the visibility modifiers

- `public` members can be accessed from anywhere that can access the object.
- `protected` members can be accessed inside the declaring class and its subclasses.
- `private` members can be accessed only inside the class that declares them.

Use the least public visibility that fits the class's job. Public methods form the class's usable interface; internal details can stay private.

## Protect a value with private visibility

```php
<?php
class GiftCard
{
    private int $balanceCents;

    public function __construct(int $startingBalanceCents)
    {
        if ($startingBalanceCents < 0) {
            throw new InvalidArgumentException("Balance cannot be negative.");
        }
        $this->balanceCents = $startingBalanceCents;
    }

    public function balanceCents(): int
    {
        return $this->balanceCents;
    }

    public function spend(int $amountCents): void
    {
        if ($amountCents <= 0 || $amountCents > $this->balanceCents) {
            throw new InvalidArgumentException("Invalid spend amount.");
        }
        $this->balanceCents -= $amountCents;
    }
}

$card = new GiftCard(2500);
$card->spend(700);
echo $card->balanceCents();
?>
```

Outside code cannot assign an arbitrary negative amount to `balanceCents`. The public method checks the new state before changing it.

## Use protected members in a class family

```php
<?php
class Message
{
    protected string $text;

    public function __construct(string $text)
    {
        $this->text = $text;
    }
}

class AlertMessage extends Message
{
    public function label(): string
    {
        return "Alert: " . $this->text;
    }
}
?>
```

The subclass can use the protected property. Code outside both classes cannot access it directly.

## Avoid unnecessary getters and setters

A getter or setter is useful when it expresses a meaningful operation or rule. Do not automatically make every property public and then add methods that merely expose it without purpose.

```php
public function rename(string $newName): void
{
    $newName = trim($newName);
    if ($newName === "") {
        throw new InvalidArgumentException("Name cannot be blank.");
    }
    $this->name = $newName;
}
```

## Solved review questions

1. **Which visibility allows access from anywhere?** `public`.
2. **Can a subclass access a protected member?** Yes, from its class code.
3. **Can a subclass access a parent's private member directly?** No. Use a protected/public operation supplied by the parent.
4. **Why hide an object's balance?** The class can enforce invariants and prevent invalid changes.

## Solved exercises

1. **Make a helper method available only inside its class.** Declare it `private function calculateTotal(): int`.
2. **Allow subclasses to inspect a shared label but hide it from outside code.** Declare the property `protected`.
3. **Why can a public setter be risky?** If it accepts every value without checks, callers may put the object into an invalid state.

## Solved coding challenge: controlled stock item

Store stock privately, expose a read-only count, and reject attempts to remove more items than are available.

```php
<?php
class StockItem
{
    public function __construct(
        private string $name,
        private int $quantity
    ) {
        if (trim($this->name) === "" || $this->quantity < 0) {
            throw new InvalidArgumentException("Name and quantity must be valid.");
        }
        $this->name = trim($this->name);
    }

    public function details(): string
    {
        return $this->name . ": " . $this->quantity . " available";
    }

    public function remove(int $count): void
    {
        if ($count < 1 || $count > $this->quantity) {
            throw new InvalidArgumentException("Cannot remove that quantity.");
        }
        $this->quantity -= $count;
    }
}

$item = new StockItem("Field notebook", 12);
$item->remove(3);
echo htmlspecialchars($item->details(), ENT_QUOTES, "UTF-8");
?>
```

| [Previous: Control Object Cleanup with Destructors](078-control-object-cleanup-with-destructors.md) | [All chapters](../README.md) | [Next: Extend Classes with Inheritance](080-extend-classes-with-inheritance.md) |
| --- | :---: | ---: |

## References

- [Visibility](https://www.php.net/manual/en/language.oop5.visibility.php)
