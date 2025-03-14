# Hello World in Odoo 18 EE

Welcome to the Hello World guide for Odoo 18 Enterprise Edition development! This guide will walk you through creating your first Odoo module.

## Table of Contents
1. [Module Structure](#module-structure)
2. [Basic Implementation](#basic-implementation)
3. [Advanced Features](#advanced-features)
4. [Testing & Deployment](#testing--deployment)

## Module Structure

Create a new directory structure for your module:

```
hello_world/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── hello_world.py
├── views/
│   └── hello_world_views.xml
└── security/
    └── ir.model.access.csv
```

## Basic Implementation

### 1. Manifest File (`__manifest__.py`)

```python
{
    'name': 'Hello World',
    'version': '18.0.1.0.0',
    'category': 'Extra Tools',
    'summary': 'Basic Hello World Example',
    'description': """
        Hello World module for Odoo 18 Enterprise Edition
        ===============================================
        This module demonstrates basic Odoo development concepts.
    """,
    'author': 'Your Name',
    'website': 'https://www.example.com',
    'depends': ['base'],
    'data': [
        'security/ir.model.access.csv',
        'views/hello_world_views.xml',
    ],
    'installable': True,
    'application': True,
}
```

### 2. Model Definition (`models/hello_world.py`)

```python
from odoo import models, fields, api

class HelloWorld(models.Model):
    _name = 'hello.world'
    _description = 'Hello World Message'
    
    name = fields.Char(string='Message', required=True)
    description = fields.Text(string='Description')
    date = fields.Date(string='Date', default=fields.Date.today)
    
    @api.model
    def say_hello(self):
        return {
            'type': 'ir.actions.client',
            'tag': 'display_notification',
            'params': {
                'message': 'Hello Odoo World!',
                'type': 'success',
            }
        }
```

### 3. View Definition (`views/hello_world_views.xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<odoo>
    <!-- Form View -->
    <record id="view_hello_world_form" model="ir.ui.view">
        <field name="name">hello.world.form</field>
        <field name="model">hello.world</field>
        <field name="arch" type="xml">
            <form>
                <header>
                    <button name="say_hello" 
                            string="Say Hello" 
                            type="object" 
                            class="oe_highlight"/>
                </header>
                <sheet>
                    <group>
                        <field name="name"/>
                        <field name="description"/>
                        <field name="date"/>
                    </group>
                </sheet>
            </form>
        </field>
    </record>

    <!-- Action and Menu -->
    <record id="action_hello_world" model="ir.actions.act_window">
        <field name="name">Hello World</field>
        <field name="res_model">hello.world</field>
        <field name="view_mode">tree,form</field>
    </record>

    <menuitem id="menu_hello_world"
              name="Hello World"
              action="action_hello_world"
              sequence="10"/>
</odoo>
```

## Testing & Deployment

### 1. Basic Test Case

Create `tests/test_hello_world.py`:

```python
from odoo.tests.common import TransactionCase

class TestHelloWorld(TransactionCase):
    def test_create_message(self):
        message = self.env['hello.world'].create({
            'name': 'Test Message',
            'description': 'Test Description',
        })
        self.assertEqual(message.name, 'Test Message')
```

### 2. Installation Steps

1. Place the module in your addons directory
2. Update the apps list in Odoo
3. Find and install "Hello World" module
4. Access via menu: Hello World

## Common Issues & Solutions

1. **Module Not Visible**
   - Check `__manifest__.py` formatting
   - Update apps list
   - Check addons path

2. **Access Rights Error**
   - Verify `ir.model.access.csv` entries
   - Check user permissions

## Next Steps

1. Add more complex models
2. Implement business logic
3. Add reports
4. Create wizards
5. Add automated tests

## Resources

- [Odoo 18 Documentation](https://www.odoo.com/documentation/18.0/)
- [OWL Documentation](https://github.com/odoo/owl)
- [Odoo Development Guidelines](https://www.odoo.com/documentation/18.0/developer/misc/guidelines.html)

## Need Help?

- Check [Odoo Forums](https://www.odoo.com/forum/help-1)
- Join [Odoo Community](https://odoo-community.org/)
- Review [Common Issues](https://www.odoo.com/documentation/18.0/developer/howtos/rdtraining/N_debugging.html) 