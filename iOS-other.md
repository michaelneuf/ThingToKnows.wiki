# # iOS Languages string

*[Learn how to work with string](iOS-Languages-string)

# Create repeated task (Timer)

    let timer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { _ in
        self.eachSecond()
    }

# Tint image color
    myimage.image = myimage.image!.withRenderingMode(.alwaysTemplate)
    myimage.tintColor = color