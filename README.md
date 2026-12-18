# Transform PHP to TypeScript

[![Latest Version on Packagist](https://img.shields.io/packagist/v/spatie/typescript-transformer.svg?style=flat-square  )](https://packagist.org/packages/spatie/typescript-transformer)
[![Tests](https://github.com/spatie/typescript-transformer/actions/workflows/run-tests.yml/badge.svg)](https://github.com/spatie/typescript-transformer/actions/workflows/run-tests.yml)
[![PHPStan](https://github.com/spatie/typescript-transformer/actions/workflows/phpstan.yml/badge.svg)](https://github.com/spatie/typescript-transformer/actions/workflows/phpstan.yml)
[![Total Downloads](https://img.shields.io/packagist/dt/spatie/typescript-transformer.svg?style=flat-square)](https://packagist.org/packages/spatie/typescript-transformer)

This package allows you to convert PHP classes & more to TypeScript. You can find the full documentation [on our website](https://spatie.be/docs/typescript-transformer/v3/introduction).

This class...

```php
#[TypeScript]
class User
{
    public int $id;
    public string $name;
    public ?string $address;
}
```

... will be converted to this TypeScript type:

```ts
export type User = {
    id: number;
    name: string;
    address: string | null;
}
```

Here's another example.

```php
enum Languages: string
{
    case TYPESCRIPT = 'typescript';
    case PHP = 'php';
}
```

The `Languages` enum will be converted to:

```tsx
export type Languages = 'typescript' | 'php';
```

The package also reads your docblocks, links types to each other and lets you tweak the output with attributes:

```php
#[TypeScript]
class Post
{
    public string $title;

    public PostStatus $status;

    public Author $author;

    /** @var array<int, Author> */
    public array $coAuthors;

    /** @var array<string, string> */
    public array $translations;

    /** @var array{width: int, height: int} */
    public array $cover;

    public DateTimeImmutable $publishedAt;

    #[Optional]
    public ?string $excerpt;

    #[Hidden]
    public string $internalNotes;

    #[LiteralTypeScriptType('`#${string}`')]
    public string $color;
}
```

This will be converted to:

```ts
export type Post = {
    title: string;
    status: PostStatus;
    author: Author;
    coAuthors: Author[];
    translations: Record<string, string>;
    cover: {
        width: number;
        height: number;
    };
    publishedAt: string;
    excerpt?: string | null;
    color: `#${string}`;
};
```

Generic classes are supported using `@template`:

```php
/**
 * @template T
 */
#[TypeScript]
class Paginated
{
    /** @var array<int, T> */
    public array $items;

    public int $total;
}

#[TypeScript]
class Blog
{
    /** @var Paginated<Post> */
    public Paginated $posts;
}
```

This will be converted to:

```ts
export type Paginated<T> = {
    items: T[];
    total: number;
};

export type Blog = {
    posts: Paginated<Post>;
};
```

The `ModuleWriter` creates a module for each PHP namespace and adds imports where needed:

```ts
// types/App/Data/index.ts
import { PostStatus } from '../Enums';

export type Post = {
    title: string;
    status: PostStatus;
};

// types/App/Enums/index.ts
export type PostStatus = 'draft' | 'published';
```

You configure what should be transformed and how it should be written:

```php
$config = TypeScriptTransformerConfigFactory::create()
    ->transformer(new EnumTransformer())
    ->transformer(new AttributedClassTransformer())
    ->transformDirectories(__DIR__.'/src')
    ->replaceType(DateTimeInterface::class, 'string')
    ->writer(new ModuleWriter())
    ->outputDirectory(__DIR__.'/resources/types');

TypeScriptTransformer::create($config)->execute();
```

And that's just the beginning! TypeScript transformer can also write global namespace declaration files, format the
output with Prettier or ESLint, watch your files for changes and even allows you to create TypeScript functions. You can
add your own transformers, providers and writers when you need something the package doesn't offer out of the box.

Using Laravel? Then take a look at [laravel-typescript-transformer](https://github.com/spatie/laravel-typescript-transformer).

It sets everything up for you and adds support for Laravel specific features like typed routes, controllers
and [laravel-data](https://github.com/spatie/laravel-data) objects.

You can find the full documentation [here](https://spatie.be/docs/typescript-transformer/v3/introduction).

## Support us

[<img src="https://spatie.be/github-ad-image/typescript-transformer.jpg" width="419px" />](https://spatie.be/github-ad-click/typescript-transformer)

We invest a lot of resources into creating [best in class open source packages](https://spatie.be/open-source). You can
support us by [buying one of our paid products](https://spatie.be/open-source/support-us).

We highly appreciate you sending us a postcard from your hometown, mentioning which of our package(s) you are using.
You'll find our address on [our contact page](https://spatie.be/about-us). We publish all received postcards
on [our virtual postcard wall](https://spatie.be/open-source/postcards).

## Installation

You can install the package via composer:

```bash
composer require spatie/typescript-transformer
```

## Testing

```bash
composer test
```

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

## Contributing

Please see [CONTRIBUTING](https://github.com/spatie/.github/blob/main/CONTRIBUTING.md) for details.

## Security Vulnerabilities

Please review [our security policy](../../security/policy) on how to report security vulnerabilities.

## Credits

- [Ruben Van Assche](https://github.com/rubenvanassche)
- [All Contributors](../../contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
